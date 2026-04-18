A partir de las nuevas HU se llevo un proceso de estimación utilizando el método de **Planning Poker**. Para la asignación de *Story Points* se utilizó la serie de Fibonacci con valores desde 0 hasta 89. Tras realizar este proceso de manera conjunta se obtuvieron los siguientes valores:

| HU | Puntaje |
| :--- | :---: |
| [Gestión de Perfil Financiero y Antecedentes](https://github.com/JaimeYi/GRUPO02-2026-PROYINF/issues/9) | 13 |
| [Sugerencia de Monto Óptimo y Plazo](https://github.com/JaimeYi/GRUPO02-2026-PROYINF/issues/10) | 55 |
| [Indicador de Probabilidad de Aprobación Previa](https://github.com/JaimeYi/GRUPO02-2026-PROYINF/issues/11) | 13 |
| [Autocompletado mediante Captura Digital de Antecedentes](https://github.com/JaimeYi/GRUPO02-2026-PROYINF/issues/12) | 89 |
| [Mensajes Guía y Justificación Dinámica en el Simulador](https://github.com/JaimeYi/GRUPO02-2026-PROYINF/issues/13) | 13 |

Por lo que, como puede observarse en la tabla, la HU con mayor prioridad fue `Autocompletado mediante Captura Digital de Antecedentes`. Para llevar a cabo la implementación se descompuso la HU en las siguientes tareas:

### Recepción y Manejo del Archivo
**Objetivo:** Preparar el servidor para recibir el documento desde el cliente de forma segura y en el formato correcto.
* **Qué incluye:**
    * Crear un endpoint que reciba la petición desde el frontend.
    * Implementar la lógica para procesar el archivo recibido.

### Integración con la IA y Extracción de Datos
**Objetivo:** Conectar el sistema con Gemini para "leer" el documento y obtener la información estructurada.
* **Qué incluye:**
    * Configurar la conexión con la API.
    * Diseñar el *prompt* para que analice la liquidación de sueldo y devuelva los datos requeridos estrictamente en formato JSON.
    * Limpiar la respuesta de la IA para asegurar que el backend pueda leer el JSON sin problemas.

### Integración Completa y Pruebas
**Objetivo:** Unir el frontend y el backend, asegurando que el flujo completo funcione de inicio a fin y sin caídas.
* **Qué incluye:**
    * Conectar la respuesta exitosa del backend con el autocompletado del formulario en el frontend.
    * Implementar validaciones de los datos (ej. verificar que el RUT extraído sea válido o que el sueldo sea un número).