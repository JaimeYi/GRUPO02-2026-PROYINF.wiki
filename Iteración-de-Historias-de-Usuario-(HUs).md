Como resultado de una reunión de análisis del equipo de desarrollo, y tomando como base la ejecución de pruebas unitarias del Hito 3 junto con la evaluación de arquitectura (ATAM) de éste Hito 4, se decidió someter a revisión e iterar las Historias de Usuario 8 y 10, que eran las que llevaban avances en código este semestre. El objetivo de esta iteración es alinear el sistema con los atributos de calidad de Seguridad y Robustez, integrando bloques de control de excepciones y sanitización de datos.

## Resumen de Diagnóstico de HUs

| ID | Historia de Usuario | Estado | Justificación Breve |
| :--- | :--- | :--- | :--- |
| **HU 8** | Sugerencia de Monto Óptimo y Plazo | **Modificar (v2.0)** | Se incorporan criterios de aceptación para el manejo de excepciones internas y sanitización de identificadores (RUT), previniendo caídas del sistema detectadas en las pruebas unitarias. |
| **HU 10**| Autocompletado mediante Captura Digital | **Modificar (v2.0)** | Se añaden criterios para sanitizar las respuestas de la IA y asegurar la eliminación de archivos temporales mediante bloques `catch/finally`, mitigando vulnerabilidades y saturación de almacenamiento. |

---

## Detalle de la Iteración: HU 8 - Sugerencia de Monto Óptimo y Plazo (Versión 2.0)
Se mantienen los criterios originales de visualización y modificación manual, y se integran nuevos criterios orientados a la robustez. Estos criterios ya son cumplidos a partir de los cambios realizados en código desde el hito anterior gracias a las pruebas unitarias.

### Rationale
Durante las pruebas unitarias automatizadas del Hito 3, se evidenció que la falta de validación de entradas y la ausencia de manejo de excepciones en los controladores provocaban timeouts o caídas en la base de datos (errores de tipo de dato). Para satisfacer el atributo de calidad de Robustez, se itera la HU obligando a que el backend cuente con flujos alternativos (`try-catch`) cuando no hay datos previos y exija la sanitización del RUT antes de consultar la base de datos.

---

## Detalle de la Iteración: HU 10 - Autocompletado mediante Captura Digital de Antecedentes (Versión 2.0)
Se mantienen los criterios originales de extracción automática y edición manual, integrando nuevos criterios de seguridad. Se trabajó en código de backend para poder cumplir estos criterios

### Rationale
La integración con servicios externos de IA introduce incertidumbre en la estructura de los datos devueltos. Basándonos en la experiencia del Hito 3, donde la entrada de datos no sanitizados corrompía las transacciones, se hace necesario validar y sanitizar el JSON proveniente de la IA antes de inyectarlo en el sistema. Adicionalmente, por principios de Seguridad y Rendimiento, se itera la HU para asegurar que el ciclo de vida de los archivos adjuntos se gestione en bloques `try-catch-finally`, garantizando la destrucción de archivos temporales sensibles incluso si el procesamiento de la IA falla.