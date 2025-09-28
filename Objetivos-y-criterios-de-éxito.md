### 1) Accesible para todos (WCAG AA, lenguaje claro)
- **Logro:** la UI se usa con teclado, los textos son comprensibles y se cumple WCAG AA.
- **Evidencia:** informe de accesibilidad sin observaciones A/AA y checklist manual (lector de pantalla, foco, contraste).

### 2) Cumplimiento y seguridad
- **Logro:** requisitos regulatorios/privacidad mapeados a controles y sin hallazgos críticos de seguridad.
- **Evidencia:** matriz requisito→control aprobada por Compliance/Sec y acta de threat modeling; trazas de contrato/pagaré y consentimientos.

### 3) Rapidez de principio a fin (con ruta express para campañas)
- **Logro:** el cliente completa el flujo en **pocos minutos**; en campañas no requiere intervención humana.
- **Evidencia:** recorridos instrumentados que muestran tiempos (≈ **5 min** general, **≈ 2 min** campañas) y conteo de pasos/campos.

### 4) Simulador atractivo y reanudable (historial)
- **Logro:** el cliente ve resultados al instante, puede retomar simulaciones y una fracción relevante inicia la solicitud desde el simulador.
- **Evidencia:** embudo **Simulación→Solicitud**, tiempos de cálculo “en vivo” y registros de reanudación (historial).

### 5) Integraciones críticas encapsuladas y resilientes (biometría, ClaveÚnica, pagos)
- **Logro:** las dependencias responden **rápido y estable**, con reintentos seguros y mensajes claros ante fallas.
- **Evidencia:** tests de contrato; pruebas de degradación; métricas de latencia y errores (p. ej., **< 1 s** y **baja tasa de error**).

### 6) Eficiencia operativa (STP alto, menos toques humanos)
- **Logro:** la mayoría de los casos fluyen **de punta a punta en automático**; las excepciones quedan identificadas.
- **Evidencia:** reporte de **STP** (p. ej., **≥ 70%** general, **≥ 90%** campañas) y conteo de toques por operación.

### 7) 100% digital y disponible 24/7 con continuidad
- **Logro:** el servicio se mantiene disponible y existe plan de recuperación de operación y datos.
- **Evidencia:** SLO/SLA publicados (p. ej., **99.9%**), runbooks y plan de continuidad con **RTO/RPO** definidos.

### 8) Control de riesgo (scoring alineado, explicable y auditable)
- **Logro:** las decisiones son consistentes con la política y **explicables por caso**.
- **Evidencia:** validación del modelo (tasa de aprobación dentro de política) y reporte de error en niveles acordados (ej.: **FNR≤1%**, **FPR≤5%**); logs de reglas/variables usadas.

### 9) Transparencia en reglas de pago y condiciones
- **Logro:** antes de firmar se muestra **total a pagar, calendario y costos**; después, los documentos quedan disponibles para el cliente.
- **Evidencia:** walkthrough grabado y verificación de entrega (carpeta digital + correo).

### 10) Criterios de admisibilidad parametrizables
- **Logro:** reglas mínimas (edad, ingreso, DTI, score, etc.) se ajustan **sin despliegue**, dejan **bitácora** y dan respuesta inmediata con un motivo entendible.
- **Evidencia:** demo del panel/configuración; bitácora de cambios; registros del **pre-check** (apto/no apto en tiempo breve).

### 11) Opciones ajustadas al cliente
- **Logro:** la oferta respeta el **máximo permitido** por simulación y riesgo; el cliente puede **aceptar un monto menor** y ver el recálculo sin fricción.
- **Evidencia:** casos ilustrativos y métricas de recálculo en UI (respuesta fluida al ajustar monto/plazo).

