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


# PRUEBAS UNITARIAS - ENDPOINT 1

## GET /api/simulator/suggestedLoan

### Descripción
Documentación de las pruebas unitarias para el endpoint de **Sugerencia de Monto Óptimo y Plazo**. Este endpoint personaliza la oferta financiera basándose en diferentes valores.

**HU Asociada:** HU-8 (Sugerencia de monto óptimo y plazo)

**Framework:** Python unittest

**Casos de Prueba:** 2 

---

## Casos de Prueba

### Usuario Autenticado
- **Clase de Equivalencia:** Usuario con sesión activa y válida
- **Entrada:** Petición GET al endpoint con cookie de sesión generada mediante un login exitoso
- **Salida Esperada:** Status 200 OK + Objeto JSON con los campos `monto`, `plazo`, `seguroDeDegravamen`, `seguroDeCesantia` y `source`
- **Validaciones:** Se verifica la integridad de la sesión y que la lógica de prioridad (Campaña > Historial > Default) entregue una respuesta estructurada

### Sesión Inactiva
- **Clase de Equivalencia:** Acceso no autorizado (Seguridad)
- **Entrada:** Petición GET directa al endpoint sin cabeceras de autenticación ni cookies de sesión
- **Salida Esperada:** Status 401 Unauthorized
- **Validaciones:** Se comprueba que el middleware `verifyToken` bloquee correctamente el acceso a datos sensibles de clientes si no existe una sesión activa

---

### Tabla 1: Caso de Prueba 1

| Campo | Descripción |
| :--- | :--- |
| **Historia de Usuario (HU)** | HU: Sugerencia de Monto Óptimo y Plazo |
| **Post-it / Tarea asociada** | Escaneo de documentos y Generacion de ofertas personalizadas |
| **Nombre del Test** | `test_obtener_sugerencia_con_auth_automatica` |
| **Contexto de ejecución** | El servidor backend está operativo en el puerto 5000. El cliente (script) inicia sesión previamente con credenciales válidas en `/api/userManagement/login` y guarda la cookie de sesión (`token`). Se consulta el endpoint `GET /api/simulator/suggestedLoan`. |
| **Inputs (Entradas)** | Cookie de sesión válida adjunta en los *Headers* de la petición. |
| **Salida Esperada** | Código HTTP 200 OK. Un objeto JSON que contiene los datos del préstamo sugerido validando que el procedimiento ha sido correcto. |

---

### Tabla 2: Caso de Prueba 2 (Seguridad)

| Campo | Descripción |
| :--- | :--- |
| **Historia de Usuario (HU)** | HU: Sugerencia de Monto Óptimo y Plazo |
| **Post-it / Tarea asociada** | Escaneo de documentos y Generacion de ofertas personalizadas |
| **Nombre del Test** | `test_rechazo_sin_sesion` |
| **Contexto de ejecución** | El servidor backend está operativo. Se simula un intento de acceso no autorizado saltándose el login. Se realiza una petición directa al endpoint protegido `GET /api/simulator/suggestedLoan`. |
| **Inputs (Entradas)** | Petición HTTP GET **sin** ninguna cookie de sesión o token. |
| **Salida Esperada** | Código HTTP 401 Unauthorized. El sistema bloquea el procesamiento y no devuelve datos financieros; el middleware `verifyToken` detiene la solicitud antes de llegar al servicio. |

# Anexo: Evidencias y Guía de Replicación de Resultados

Este apartado proporciona screenshots de las pruebas realizadas y los pasos técnicos necesarios para replicar los resultados.

---

## 1. Evidencias de Ejecución (Screenshots)

<img width="836" height="500" alt="image" src="https://github.com/user-attachments/assets/d3eea523-3b9d-449b-a6a7-d0759663c4f7" />


## 2. Guía para Replicar los Resultados

Para asegurar la correcta ejecución de los tests unitarios y la validación de la HU de "Sugerencia de Monto Óptimo y pllazo", se debe seguir este procedimiento

1. Se debe levantar el Backend y la base de datos. 

2. Dado que el **Test 1** requiere una sesion autentica para consultar los datos, se debe registrar manualmente un usuario.

3. En `Proyecto/server/tests/test_sugerencia_optima.py` debe localizar el diccionario `payload_login` y asegurarse que el *RUT* y *contraseña* sean las mismas que se utilizaron para registrarse.

4. Luego se debe ejecutar el archivo `test_sugerencia_optima.py`