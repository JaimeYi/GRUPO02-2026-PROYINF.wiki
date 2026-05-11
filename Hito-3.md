En este hito se solicitó implementar una nueva HU en el proyecto, y además se solicitó llevar a cabo un proceso de **testing** sobre dos de los endpoints existentes en el proyecto.

### Implementación de nueva HU
Para esta entrega se implemento la [HU 8](https://github.com/JaimeYi/GRUPO02-2026-PROYINF/issues/10). Se seleccionó esta HU para implementar basandonos en el proceso de planning poker realizado anteriormente, en donde esta HU fue la segunda HU con mayor cantidad de Story Points. Además de lo integrado para cumplir con la HU, también se implementó un modo DEBUG y un modo PRODUCCIÓN, esto con la finalidad de facilitar el registro de usuarios.

Para la implementación de esta HU se llevaron a cabo las siguiente tareas:
1. **Desarrollo de la Lógica de Sugerencia** – 4 horas
   * Se implementó una jerarquía de datos para decidir que lógica utilizar para sugerir un monto. La jerarquía establecida se baso en que si el cliente al cual se le sugiere el monto tiene un préstamo pre-aprobado se le sugiere dicho préstamo, en caso de no tener un préstamo pre-aprobado se le sugiere seguir con la última simulación que haya realizado, y finalmente si no se cumple ninguna de las dos situaciones anteriores se le sugiere un monto estándar (establecido en $1.000.000 con 12 cuotas de manera referencial).

2. **Creación y Estilizado del Panel de Bienvenida** – 5 horas
   * Creación de un panel que recibe al usuario al entrar al simulador, con textos que se adaptan dinámicamente según el tipo de sugerencia (préstamo pre-aprobado vs. simulaciones realizadas anteriormente).
   * Integración de botones de acción para "Aceptar sugerencia" (precarga de datos) o "Configurar manualmente" (limpieza de formulario).

3. **Implementación de Reglas de Negocio y Sesión** – 4 horas
   * Programación de la lógica para que el panel solo aparezca una vez por visita, evitando ser intrusivo para el usuario recurrente.
   * Inclusión de un acceso directo en el simulador para que el usuario pueda volver a consultar su sugerencia personalizada en cualquier momento si la cerró inicialmente.
   * Ajuste de los procesos de inicio y cierre de sesión para que el rastro de la sugerencia se limpie correctamente, permitiendo que un nuevo usuario vea su propia información al entrar.

4. **Herramientas de Soporte y Validación** – 3 horas
   * Creación de un interruptor global para habilitar o deshabilitar la validación de RUT, facilitando las pruebas rápidas de los formularios.
   * Implementación de una alerta en la barra de navegación para informar cuando el sistema se encuentra en modo de pruebas.

El tiempo empleado en cada una de estas tareas se puede ver en la siguiente tabla:
| **Tarea**         | **Descripción general**                   | **Tiempo empleado** |
|-------------------|-------------------------------------------|---------------------|
| Lógica Backend    | Obtención y jerarquía de datos por RUT    | 4 horas             |
| Interfaz Frontend | Creación y centrado del panel interactivo | 5 horas             |
| Experiencia (UX)  | Reglas de sesión y persistencia           | 4 horas             |
| Soporte/Debug     | Flag de producción y saltos de validación | 3 horas             |
| **Total**         |                                           | **16 horas**        |
### Casos de prueba
#### PRUEBAS UNITARIAS - ENDPOINT 1

##### GET /api/simulator/suggestedLoan

###### Descripción
Documentación de las pruebas unitarias para el endpoint de **Sugerencia de Monto Óptimo y Plazo**. Este endpoint personaliza la oferta financiera basándose en diferentes valores.

**HU Asociada:** HU-8 (Sugerencia de monto óptimo y plazo)

**Framework:** Python unittest

**Casos de Prueba:** 2 

---

##### Casos de Prueba

###### Usuario Autenticado
- **Id del caso:** TC-001
- **Clase de Equivalencia:** Usuario con sesión activa y válida
- **Entrada:** Petición GET al endpoint con cookie de sesión generada mediante un login exitoso
- **Salida Esperada:** Status 200 OK + Objeto JSON con los campos `monto`, `plazo`, `seguroDeDegravamen`, `seguroDeCesantia` y `source`
- **Validaciones:** Se verifica la integridad de la sesión y que la lógica de prioridad (Campaña > Historial > Default) entregue una respuesta estructurada

###### Sesión Inactiva
- **Id del caso:** TC-002 
- **Clase de Equivalencia:** Usuario con acceso no autorizado
- **Entrada:** Petición GET directa al endpoint sin cabeceras de autenticación ni cookies de sesión
- **Salida Esperada:** Status 401 Unauthorized
- **Validaciones:** Se comprueba que el middleware `verifyToken` bloquee correctamente el acceso a datos sensibles de clientes si no existe una sesión activa

---

###### Tabla 1: Caso de Prueba 1

| Campo | Descripción |
| :--- | :--- |
| **Historia de Usuario (HU)** | HU: Sugerencia de Monto Óptimo y Plazo |
| **Post-it / Tarea asociada** | Escaneo de documentos y Generacion de ofertas personalizadas |
| **Nombre del Test** | `test_obtener_sugerencia_con_auth_automatica` |
| **Contexto de ejecución** | El servidor backend está operativo en el puerto 5000. El cliente (script) inicia sesión previamente con credenciales válidas en `/api/userManagement/login` y guarda la cookie de sesión (`token`). Se consulta el endpoint `GET /api/simulator/suggestedLoan`. |
| **Inputs (Entradas)** | Cookie de sesión válida adjunta en los *Headers* de la petición. |
| **Salida Esperada** | Código HTTP 200 OK. Un objeto JSON que contiene los datos del préstamo sugerido validando que el procedimiento ha sido correcto. |

---

###### Tabla 2: Caso de Prueba 2 (Seguridad)

| Campo | Descripción |
| :--- | :--- |
| **Historia de Usuario (HU)** | HU: Sugerencia de Monto Óptimo y Plazo |
| **Post-it / Tarea asociada** | Escaneo de documentos y Generacion de ofertas personalizadas |
| **Nombre del Test** | `test_rechazo_sin_sesion` |
| **Contexto de ejecución** | El servidor backend está operativo. Se simula un intento de acceso no autorizado saltándose el login. Se realiza una petición directa al endpoint protegido `GET /api/simulator/suggestedLoan`. |
| **Inputs (Entradas)** | Petición HTTP GET **sin** ninguna cookie de sesión o token. |
| **Salida Esperada** | Código HTTP 401 Unauthorized. El sistema bloquea el procesamiento y no devuelve datos financieros; el middleware `verifyToken` detiene la solicitud antes de llegar al servicio. |

##### Anexo: Evidencias y Guía de Replicación de Resultados

Este apartado proporciona screenshots de las pruebas realizadas y los pasos técnicos necesarios para replicar los resultados.

---

###### 1. Evidencias de Ejecución (Screenshots)

<img width="839" height="501" alt="ssEP1" src="https://github.com/user-attachments/assets/4b2a459d-48f8-40d4-aeac-cc24f4855d0d" />

###### 2. Guía para Replicar los Resultados

Para asegurar la correcta ejecución de los tests unitarios y la validación de la HU de "Sugerencia de Monto Óptimo y pllazo", se debe seguir este procedimiento

1. Se debe levantar el Backend y la base de datos. 

2. Dado que el **Test 1** requiere una sesion autentica para consultar los datos, se debe registrar manualmente un usuario.

3. En `Proyecto/server/tests/test_sugerencia_optima.py` debe localizar el diccionario `payload_login` y asegurarse que el *RUT* y *contraseña* sean las mismas que se utilizaron para registrarse.

4. Luego se debe ejecutar el archivo `test_sugerencia_optima.py`

___  


#### PRUEBAS UNITARIAS - ENDPOINT 2

##### POST /api/simulator/calculateCredit

##### Descripción
- **Endpoint:** `POST /api/simulator/calculateCredit`
- **Descripción:** Calcula un crédito de consumo con seguros y genera un registro en el historial
- **Framework:** Python unittest
- **HU Asociada:** HU-1 (Simulación de préstamo)

---

##### Casos de Prueba

###### Cálculo Exitoso con Datos Válidos
- **Id del caso:** TC-003
- **Clase de Equivalencia:** Valores normales y completos.
- **Entrada:** Petición POST al endpoint con un payload JSON que incluye todos los campos obligatorios y válidos.
- **Salida Esperada:** Status 200 OK + Objeto JSON con los cálculos correspondientes.
- **Validaciones:** Se verifica que el status code sea 200, que todos los valores devueltos sean mayores a 0, que el cálculo lógico del costo de seguros y el CTC sean correctos.

###### Rechazo por Datos Incompletos
- **Id del caso:** TC-004 
- **Clase de Equivalencia:** Valor faltante en campo obligatorio (Frontera / Inválida)
- **Entrada:** Petición POST al endpoint omitiendo intencionalmente el campo obligatorio `montoSimulacion` dentro del payload JSON, pero enviando el resto de los parámetros correctamente.
- **Salida Esperada:** Status 400 Bad Request o 500 Internal Server Error + Objeto JSON indicando el error.
- **Validaciones:** Se comprueba que el sistema rechace la solicitud por la falta de un campo clave, que no se generen datos financieros en la respuesta ni se registre una simulación inválida en la base de datos.

---
###### Tabla 3: Caso de Prueba 1

| Campo | Descripción |
| :--- | :--- |
| **Historia de Usuario (HU)** | HU-001: Simulación de préstamo |
| **Post-it / Tarea asociada** | Inputs de simulación de préstamo válidos |
| **Nombre del Test** | `test_tc003_calcular_credito_datos_validos` |
| **Contexto de ejecución** | El servidor backend está operativo en el puerto 5000. Se simula la petición de un usuario invitado (noCliente) generando un UUID aleatorio para la sesión. Se consulta el endpoint `POST /api/simulator/calculateCredit` |
| **Inputs (Entradas)** | Payload JSON en el cuerpo de la petición con todos los campos válidos: `plazoCredito` (12), `seguroDeCesantia` (1), `seguroDeDegravamen` (1), `montoSimulacion` (500000), `userType` ("noCliente") y `userID` (UUID). |
| **Salida Esperada** | Código HTTP 200 OK. Un objeto JSON que contiene los resultados matemáticos del crédito (`cuotaMensual`, `ctc`, `tasaInteres`, `cae`, `costoSeguros`), validando que el cálculo es correcto y los valores son mayores a 0. |
---
###### Tabla 4: Caso de Prueba 2

| Campo | Descripción |
| :--- | :--- |
| **Historia de Usuario (HU)** | HU-001: Simulación de préstamo |
| **Post-it / Tarea asociada** | Manejo de errores y validación de campos obligatorios en el simulador |
| **Nombre del Test** | `test_tc004_rechazar_dato_incompleto` |
| **Contexto de ejecución** | El servidor backend está operativo en el puerto 5000. Se envía una petición simulando un usuario invitado, pero se omite intencionalmente un dato crucial para forzar la validación de seguridad del endpoint `POST /api/simulator/calculateCredit` |
| **Inputs (Entradas)** | Payload JSON en el cuerpo de la petición incompleto. Faltando intencionalmente el campo obligatorio `montoSimulacion`. Se envían los demás datos correctamente. |
| **Salida Esperada** | Código HTTP 400 Bad Request o 500 Internal Server Error. Un objeto JSON que contiene un mensaje de error indicando el fallo, asegurando que no se entreguen cálculos financieros (`cuotaMensual`, `ctc`, etc.) si faltan datos base. |

---

##### Relación con Historias de Usuario

###### HU-001: Simular Crédito de Consumo
**Descripción:** Como cliente, quiero simular distintas condiciones de préstamo (monto, plazo, tasa de interés, valor cuota) para poder así comparar opciones y elegir la que mejor se adapte a mi capacidad de pago.

**Escenarios cubiertos:**
- **Escenario 1 (TC-003):** Usuario ingresa datos válidos → sistema calcula crédito → muestra resultado
- **Escenario 2 (TC-004):** Usuario omite campo → sistema rechaza → muestra error 

---

##### Anexo: Evidencias y Guía de Replicación de Resultados

#### Evidencia de ejecución (ScreenShot) para TC-003
<img width="812" height="556" alt="ssTC-003" src="https://github.com/user-attachments/assets/54b44796-f96c-4e51-88c8-be794f480cc6" />

###### Evidencia de ejecución (ScreenShot) para TC-004
<img width="1221" height="867" alt="ssTC-004" src="https://github.com/user-attachments/assets/155b56bc-a300-4ce6-8451-b2fb0809279d" />

###### Observaciones sobre el caso TC-004
Análisis del Defecto: Al ejecutar la prueba, el sistema no rechazó la solicitud incompleta. En lugar de devolver el código de error esperado (400 o 500), la API respondió con un `Status Code: 200 OK` y calculó valores financieros que no se deberían haber calculado (ej. `cuotaMensual: 162`) basándose en la ausencia del campo obligatorio `montoSimulacion`. Esto evidencia una falta de validación en la capa del controlador del endpoint, aún así el código logra manejar el error y conservar la ejecución del script,
no obstante decidimos dejar la entrega de esta manera debido a las sugerencias del hito 3.

## PD
Agrupamos toda la documentación del hito en esta sección para mayor facilidad en la revisión.