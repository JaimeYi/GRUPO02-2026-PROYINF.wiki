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
