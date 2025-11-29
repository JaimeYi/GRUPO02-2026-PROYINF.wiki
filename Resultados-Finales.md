## Funcionalidades implementadas
1. **Simulador de préstamos (monto, plazo, tasa de interés y valor cuota)**: Se emplea correctamente el simulador de prestamos con todas las características solicitadas.
2. **Historial de simulaciones**: Se emplea un historial funcional que permite volver a obtener simulaciones pasadas.
3. **Recepción digital de antecedentes y documentos de respaldo**: Se genera un sistema de recepción de antecedentes, los cuales son revisados por Gemini mediante su API.
4. **Frontend disruptivo y novedoso**: Se implementa una estética disruptiva con colores y transparencias, que se aleja de la estética de "tonos de grises" actual.
5. **Sistema de registro de usuarios y login**: Se implementa el sistema de usuarios, permitiendo solicitar el crédito solamente si estás registrado.

## Funcionalidades pendientes
1. **Desembolso del préstamo a la cuenta bancaria del cliente**: Debido a que aún no tenemos acceso a API's que conecten bancos no pudimos implementar esta función
2. **Sistema de scoring automatizado**: Debido a dificultades técnicas durante el desarrollo de este hito se prefirió por generar un prototipo de demostración del sistema ya que las conexiones del scoring con backend fallaron.
3. **Validación de antecedentes (DICOM)**: Debido a la falta de conexión con las API's de antecedentes no pudimos implementar esta función.
4. **Validación biométrica y clave única**:Debido a la falta de conexión con las API's de clave única y biometría no pudimos implementar esta función.

## Matriz de trazabilidad
En base a lo descrito en el enunciado, asumimos que la matriz de trazabilidad solo debe ser sobre las funcionalidades que sí se lograron implementar. A falta de ejemplos claros, asumimos que solo se debe asociar las funcionalidades con las Historias de Usuario y no mostrar el progreso o avance de las mismas a través de simbología debido a la estructura de la matriz.
|       | HU1: Simulación de Préstamo | HU2: Solicitud de préstamo 100% digital | HU3: Desembolso inmediato | HU4: Evaluación de Riesgo Automatizada | HU5: Pago de cuotas | HU6: Interfaz disruptiva y novedosa |
|-------|----------------------------|---------------------|--------------|--------------------|---------------|--------|
| Funcionalidad 01: Simulador de préstamos | ✔ | ✔ |  |  |  | ✔ |
| Funcionalidad 02: Historial de simulaciones | ✔ |  |  |  |  | ✔ |
| Funcionalidad 03: Recepción digital de antecedentes y documentos de respaldo |  |  |  | ✔ |  |  |
| Funcionalidad 04: Frontend disruptivo y novedoso |  |  |  |  |  | ✔ |
| Funcionalidad 05: Sistema de registro de usuarios y login |  |  |  | ✔ |  |  |

## Conclusiones finales
A pesar del nivel de avance se logró obtener mejoras marginales por sobre las plataformas de solicitud de credito digitales actualmente en el mercado,
demostrando que los diseños y experiencias usuarias de estas dejan que desear. Habiendo dicho eso, el proyecto no logró
llegar al nivel deseado en muchas de las historias de usuario, siendo el uso de API's externas y sistemas oficiales
una gran barrera de entrada, limitando las aspiraciones de cualquier prototipo a demostraciones UI/UX o mock-ups en el mejor de los casos.

Uno de los factores limitantes al desarrollo deseado del proyecto fue una deficiente modularización y planificación previa de los componentes
a nivel de código, siendo estos desarrollados de manera ad-hoc, a pesar de las historias de usuario definidas y toda la documentación realizada. El uso deficiente de ésta causó los errores a los que nos hemos enfrentado a lo largo del desarrollo del proyecto, de haber sido aprovechada se podría
haber hecho un uso más eficiente del tiempo de trabajo.

Los avances positivos y destacables pueden ser atribuidos en gran parte a las ocaciones en las que se realizó una división del trabajo efectiva, al distribuir las tareas con asignaciones claras para los integrantes en tareas mas pequeñas, subdividiendo las historias de usuario en sus componentes más trabajables. 
