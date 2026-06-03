
## Concern 1: Disponibilidad y Tolerancia a Fallos ante Servicios Externos

* **Atributo de Calidad Principal:** Disponibilidad / Robustez.
* **Descripción del Concern:** De acuerdo con nuestro Diagrama de Contexto, el sistema interactúa de manera crítica con múltiples entidades externas (Servicio de Autenticación, Servicio de Información Crediticia/DICOM, Pasarela de Pagos y Firma Digital). El cliente requiere que el flujo de la aplicación no sufra caídas catastróficas (errores 500 o congelamiento de la interfaz) si una de estas APIs de terceros experimenta latencia o indisponibilidad temporal.
* **Decisión de Diseño Arquitectónico:** Se define el desacoplamiento de las llamadas a servicios externos en la capa de controladores de Express mediante el uso de estructuras asíncronas con manejadores de excepciones (try/catch) y la definición de Timeouts estrictos. Ante la caída del servicio de información crediticia, el backend está diseñado para no bloquear la experiencia del usuario, permitiendo almacenar la solicitud en la base de datos PostgreSQL local bajo el estado "Pendiente de Validación" para su posterior procesamiento en segundo plano.
* **Trade-offs (Compromisos):**
    * **Ganancia:** Alta *Disponibilidad* y *Usabilidad*, garantizando que el cliente final pueda completar el envío de su solicitud sin frustración.
    * **Sacrificio:** Se sacrifica la *Consistencia Inmediata* de los datos (*Eventual Consistency*), ya que el usuario no recibirá una aprobación en tiempo real, sino una notificación de "procesamiento diferido".
* **Riesgos Asociados:** Si un servicio externo crítico pasa fuera de línea por un periodo prolongado, existe el riesgo de acumular un cuello de botella de solicitudes en estado "Pendiente" en PostgreSQL, lo que podría degradar el rendimiento de las consultas locales si no se implementa una política de expiración o colas de reintentos (*Message Queues*).

---

## Concern 2: Modificabilidad y Parametrización de las Reglas de Negocio (Engine de Scoring)

* **Atributo de Calidad Principal:** Modificabilidad
* **Descripción del Concern:** El paper guía de ATAM demuestra que la *Modificabilidad* es la preocupación dominante en los sistemas de software. El cliente requiere que las reglas de evaluación de riesgo sean altamente flexibles y adaptables ante cambios en las políticas económicas o comerciales del banco.
* **Decisión de Diseño Arquitectónico:** Se implementó un aislamiento arquitectónico estricto de la lógica de negocio mediante la separación del motor de cálculo en `src/services/scoring.service.js` y sus variables en un archivo centralizado de configuración (`src/config/scoring.config.js`). Esto encapsula los umbrales financieros, permitiendo modificar los parámetros del Scoring de créditos de consumo de manera ágil sin alterar el código fuente ejecutable del servicio ni los controladores de rutas de Express.
* **Trade-offs (Compromisos):**
    * **Ganancia:** Máxima *Modificabilidad* y mantenibilidad del software. Reduce a cero el acoplamiento directo de variables numéricas fijas (*hardcoded*) en las funciones financieras, previniendo regresiones o la introducción de bugs accidentales.
    * **Sacrificio:** Introduce una sutil sobrecarga en el desarrollo inicial debido a las capas de abstracción necesarias para inyectar la configuración en el servicio de cómputo de scores.
* **Riesgos Asociados:** Si la estructura interna de los datos que componen el perfil financiero llega a cambiar drásticamente en el futuro (por ejemplo, añadir un nuevo tipo de patrimonio), el archivo de configuración por sí solo no será suficiente, obligando a reestructurar la interfaz del esquema de validación y propagando cambios hacia el componente visual en React.

---

## Concern 3: Eficiencia y Seguridad en el Procesamiento Digital de Antecedentes (IA Gemini)

* **Atributo de Calidad Principal:** Rendimiento y Eficiencia de Recursos / Seguridad.
* **Descripción del Concern:** El nuevo flujo automatizado permite al usuario cargar su liquidación de sueldo en PDF (`POST /api/salary/upload`) para que el sistema autocomplete el formulario usando la API de Gemini 2.5 Flash. El cliente exige que este proceso no sature el almacenamiento del servidor, mantenga un tiempo de respuesta óptimo y resguarde la privacidad de los documentos financieros confidenciales del usuario.
* **Decisión de Diseño Arquitectónico:** Se diseñó una canalización temporal de archivos utilizando el middleware **Multer**. Los PDFs binarios entrantes se alojan momentáneamente en el disco local (`src/uploads`). El flujo arquitectónico síncrono obliga a que, inmediatamente después de convertir el documento en una "parte generativa" (`fileToGenerativePart`) e invocar al modelo remoto `gemini-2.5-flash`, se ejecute la instrucción de destrucción física del archivo mediante `fs.unlinkSync`.
* **Trade-offs (Compromisos):**
    * **Ganancia:** Alta *Eficiencia de Memoria RAM* (evitando desbordamientos por procesamiento en memoria de múltiples archivos binarios concurrentes) y estricto cumplimiento de *Seguridad/Privacidad* (los datos confidenciales no se persisten localmente).
    * **Sacrificio:** Se asume una penalización en el *Rendimiento de Escritura/Lectura en Disco* (I/O) al guardar y borrar físicamente el archivo por cada petición, sumado a la latencia de red dependiente del servicio externo de Google AI Studio.
* **Riesgos Asociados e Integración de Hallazgos del Hito 3 (Defecto TC-004):** Durante las pruebas del Hito 3, la ejecución del caso **TC-004** expuso un riesgo crítico de arquitectura en las fronteras del backend: ante solicitudes con campos numéricos incompletos o corruptos devueltos en la interpretación de la IA, el endpoint respondía erróneamente con un status `200 OK`, propagando datos nulos e inconsistentes al motor de Scoring. 
    