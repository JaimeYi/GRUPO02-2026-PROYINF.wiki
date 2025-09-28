### 1) Accesible para todos
- **Condición de éxito:** la UI se usa con teclado, los textos son comprensibles y se cumple WCAG AA.
- **Criterio de aceptación:** informe de accesibilidad sin observaciones A/AA y checklist manual (lector de pantalla, foco, contraste).

### 2) Cumplimiento y seguridad
- **Condición de éxito:** requisitos regulatorios/privacidad mapeados a controles y sin hallazgos críticos de seguridad.
- **Criterio de aceptación:** matriz requisito→control aprobada por Compliance/Sec y acta de threat modeling; trazas de contrato/pagaré y consentimientos.

### 3) Rapidez de principio a fin (con ruta express para campañas)
- **Condición de éxito:** el cliente completa el flujo en **pocos minutos**; en campañas no requiere intervención humana.
- **Criterio de aceptación:** recorridos instrumentados que muestran tiempos (≈ **5 min** general, **≈ 2 min** campañas) y conteo de pasos/campos.

### 4) Simulador atractivo y reanudable (historial)
- **Condición de éxito:** el cliente ve resultados al instante, puede retomar simulaciones y una fracción relevante inicia la solicitud desde el simulador.
- **Criterio de aceptación:** embudo **Simulación→Solicitud**, tiempos de cálculo “en vivo” y registros de reanudación (historial).

### 5) Integraciones críticas encapsuladas y resilientes (biometría, ClaveÚnica, pagos)
- **Condición de éxito:** las dependencias responden **rápido y estable**, con reintentos seguros y mensajes claros ante fallas.
- **Criterio de aceptación:** tests de contrato; pruebas de degradación; métricas de latencia y errores (p. ej., **< 1 s** y **baja tasa de error**).

### 6) Eficiencia operativa (STP alto, menos toques humanos)
- **Condición de éxito:** la mayoría de los casos fluyen **de punta a punta en automático**; las excepciones quedan identificadas.
- **Criterio de aceptación:** reporte de **STP** (p. ej., **≥ 70%** general, **≥ 90%** campañas) y conteo de toques por operación.

### 7) 100% digital y disponible 24/7 con continuidad
- **Condición de éxito:** el servicio se mantiene disponible y existe plan de recuperación de operación y datos.
- **Criterio de aceptación:** SLO/SLA publicados (p. ej., **99.9%**), runbooks y plan de continuidad con **RTO/RPO** definidos.

### 8) Control de riesgo (scoring alineado, explicable y auditable)
- **Condición de éxito:** las decisiones son consistentes con la política y **explicables por caso**.
- **Criterio de aceptación:** validación del modelo (tasa de aprobación dentro de política) y reporte de error en niveles acordados (ej.: **FNR≤1%**, **FPR≤5%**); logs de reglas/variables usadas.

### 9) Transparencia en reglas de pago y condiciones
- **Condición de éxito:** antes de firmar se muestra **total a pagar, calendario y costos**; después, los documentos quedan disponibles para el cliente.
- **Criterio de aceptación:** walkthrough grabado y verificación de entrega (carpeta digital + correo).

### 10) Criterios de admisibilidad parametrizables
- **Condición de éxito:** reglas mínimas (edad, ingreso, DTI, score, etc.) se ajustan **sin despliegue**, dejan **bitácora** y dan respuesta inmediata con un motivo entendible.
- **Criterio de aceptación:** demo del panel/configuración; bitácora de cambios; registros del **pre-check** (apto/no apto en tiempo breve).

### 11) Opciones ajustadas al cliente
- **Condición de éxito:** la oferta respeta el **máximo permitido** por simulación y riesgo; el cliente puede **aceptar un monto menor** y ver el recálculo sin fricción.
- **Criterio de aceptación:** casos ilustrativos y métricas de recálculo en UI (respuesta fluida al ajustar monto/plazo).

