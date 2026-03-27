El sistema desarrollado responde de manera parcial a los objetivos planteados al inicio del proyecto.

**Logros destacados:** Se cumplió con éxito la propuesta de valor relacionada con la experiencia de usuario (UX/UI). Se obtuvo un frontend disruptivo que supera estéticamente a las plataformas tradicionales del mercado, operando junto con un simulador de préstamos y un historial de simulaciones funcionales.

**Limitaciones sistémicas:** El proyecto se vio limitado en su alcance, resultando en una demo aceptable pero solo funcionando como prototipo. Esto se debió principalmente a la inaccesibilidad a APIs bancarias y gubernamentales (como DICOM o Clave Única) que impidió completar los flujos de validación y desembolso y también una deficiente planificación arquitectónica que dificultó la conexión de los módulos de scoring y evaluación de riesgo del backend con el frontend.

## Revisión de requisitos de las historias de usuario
ID | Requisito (HU) | Estado actual | Evidencia | Comentario
-- | -- | -- | -- | --
HU1 | Simulación de Préstamo: "Como cliente, quiero simular distintas condiciones de préstamo..." | Implementado | Funcionalidades 1 y 2 visibles en el sistema: Simulador de préstamos y el Historial de simulaciones integrados. | Se emplea correctamente el simulador con todas las características solicitadas y el historial permite recuperar simulaciones pasadas.
HU2 | Solicitud de préstamo 100% digital: "Como cliente, quiero poder completar mi solicitud de préstamo de manera 100% digital..." | Parcialmente implementado | API en el backend desarrollada e integrada con IA Gemini para análisis de liquidaciones de sueldo. | Limitación actual: Falta conectar dicha API del backend con un formulario visual en el frontend para completar el flujo.
HU3 | Desembolso inmediato: "Como cliente, quiero recibir el monto aprobado directamente en mi cuenta bancaria..." | No implementado | Historia de usuario en el backlog / Funcionalidad ausente en la matriz de trazabilidad. | Limitación por dependencias externas: No se cuenta con acceso a las APIs bancarias necesarias para automatizar transferencias.
HU4 | Evaluación de Riesgo Automatizada: "Como institución financiera, quiero evaluar automáticamente la solicitud mediante un modelo de scoring..." | Parcialmente implementado | Prototipo de demostración UI desarrollado y sistema de registro/login funcional (Funcionalidad 5). | Fallaron las conexiones del scoring con el backend; falta implementar esta lógica en el frontend. Además, no se pudo integrar la validación DICOM por falta de APIs externas.
HU5 | Pago de cuotas: "Como cliente, quiero poder pagar las cuotas de mis préstamos... de manera 100% online..." | No implementado | Historia de usuario en el backlog / Sin asociación en la matriz de trazabilidad. | Limitación por dependencias externas: Falta de acceso a pasarelas de pago o APIs bancarias oficiales.
HU6 | Interfaz disruptiva y novedosa: "Como institución financiera, quiero una página disruptiva, creativa, con un diseño novedoso..." | Implementado | Funcionalidad 4 visible en el sistema: Frontend con paleta de colores, transparencias y microinteracciones. | Se logró el objetivo de alejarse de la estética de "tonos de grises" típica de la competencia, mejorando significativamente la percepción visual.

## Revisión de Requisitos (Historias de Usuario)
ID | Requisito (HU) | Estado actual | Evidencia | Comentario
-- | -- | -- | -- | --
HU1 | Simulación de Préstamo | Implementado | Simulador de préstamos y el Historial de simulaciones integrados y visibles en el sistema. | Se emplea correctamente el simulador con las características solicitadas y el historial permite recuperar simulaciones pasadas.
HU2 | Solicitud de préstamo 100% digital | Parcialmente implementado | API en el backend desarrollada e integrada con IA Gemini para análisis de liquidaciones de sueldo. | Limitación actual: Falta conectar dicha API del backend con un formulario visual en el frontend y testeo.
HU3 | Desembolso inmediato | No implementado | Historia de usuario en el backlog | Limitación por dependencias externas: No se cuenta con acceso a las APIs bancarias necesarias para automatizar transferencias.
HU4 | Evaluación de Riesgo Automatizada | Parcialmente implementado | Prototipo de demostración UI desarrollado y sistema de registro/login funcional. | Falta implementar esta lógica en el frontend. Además, no se pudo integrar la validación DICOM por falta de APIs externas.
HU5 | Pago de cuotas | No implementado | Historia de usuario en el backlog | Se tiene conexión con la API de WebPay sin embargo no se tiene la lógica de estas funcionalidades desarrolladas en el backend.
HU6 | Interfaz disruptiva y novedosa | Implementado | Frontend con paleta de colores, transparencias y microinteracciones visible en el sistema. | Se logró el objetivo de alejarse de la estética de "tonos de grises" típica de la competencia, mejorando la percepción visual.
