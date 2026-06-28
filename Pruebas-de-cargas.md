### Endpoints seleccionados
Para realizar la prueba de cargas con **JMeter** seleccionaremos los siguientes endpoint:
#### Parseador de PDFs
- **Endpoint:** `POST /api/pdfParser`
 Este endpoint recibe un archivo y luego invoca el controlador `getSalaryPDF`. Las operaciones de subida de archivos, combinadas con el procesamiento de texto o llamadas a la IA Gemini, son operaciones muy pesadas.
#### El simulador de créditos
- **Endpoint:** `POST /api/simulator/calculateCredit`
Esta ruta representa una HU central del negocio, por lo que su correcto funcionamiento es vital para el producto requerido. 
#### Motor de Scoring
- **Endpoint:** `POST /api/score/compute`
Este endpoint determina el "scoring" de un usuario, por lo que un correcto funcionamiento de este endpoint proporcionará una mejor experiencia de usuario para el usuario final.
### Resultados
#### Parseador de PDFs
**Contexto de la prueba:** Se configuró un escenario de estrés moderado simulando 20 usuarios concurrentes en un periodo de 30 segundos. El resultado esperado era mantener un tiempo de respuesta promedio inferior a 2-3 segundos sin presentar caída de peticiones.

**Análisis de los resultados:** Como se evidencia en el gráfico de *Response Time* (adjunto en la carpeta `loadtest/`) y en el *Summary Report*, no se alcanzó el resultado esperado. La prueba arrojó un 80% de tasa de error en las peticiones procesadas.

**Razonamiento del fallo:** Al analizar el comportamiento del sistema bajo esta carga, se determinó que el punto de quiebre no fue provocado por el servidor backend del proyecto. El defecto de concurrencia se originó en la integración con el proveedor externo de inteligencia artificial.
Tras las primeras peticiones concurrentes, la API de Gemini comenzó a rechazar las conexiones entrantes devolviendo un error de límite de cuota (HTTP 429 - Too Many Requests). Esto se comprobó directamente en el sitio web AI Studio.

**Conclusión:** La prueba de carga realizada logra demostrar de manera exitosa que, en nuestra arquitectura actual, el límite máximo de concurrencia está dictado por las políticas de límite de peticiones del proveedor del servicio de IA, y no por el código del backend. Bajo condiciones de carga reales, si múltiples clientes intentan registrarse en el sitio web (invocando así el endpoint testeado) el sistema colapsará rápidamente. Para mitigar estos efectos se tienen dos opciones; implementar un sistema de colas para dosificar las peticiones hacia la IA, o adquirir un plan de pago que nos proporcione una mayor tasa de peticiones.