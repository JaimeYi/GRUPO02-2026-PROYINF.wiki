## Objetivos
1. Accesible para todos (WCAG AA, lenguaje claro)

- 0 issues A/AA en auditoría + navegación por teclado operable end-to-end.

- Contraste ≥ 4.5:1 y textos nivel B1 verificados.

4. Cumplimiento y seguridad

- 100% requisitos regulatorios/privacidad mapeados a controles (trazabilidad).

- Threat model sin hallazgos críticos; eventos críticos 100% trazados.

3. Rapidez E2E con ruta express (campañas)

- No-campaña: P95 ≤ 5 min, P50 ≤ 2 min hasta contrato.

- Campaña: P95 ≤ 2 min sin intervención; flujo ≤ 6 pasos y ≤ 20 campos (sin contar uploads).

4. Simulador atractivo y reanudable (historial)

- Conversión Simulación→Solicitud ≥ 35% (campaña) / ≥ 20% (no-campaña).

- Tiempo de simulación P95 ≤ 30 s; ≥ 25% reanuda en 7 días.

5. Integraciones críticas encapsuladas y resilientes

- P95 por integración ≤ 1 s; errores ≤ 0.5% con reintentos idempotentes.

- Degradación controlada/fallback y mensajes claros probados.

6. Eficiencia operativa (STP alto, menos toques)

- STP total ≥ 70%; STP campañas ≥ 90%.

- Toques humanos ≤ 0.3 por operación (promedio).

7. 100% digital y 24/7 con continuidad

- Disponibilidad objetivo 99.9% backend.

- RTO ≤ 60 min y RPO ≤ 15 min definidos en diseño.

8. Control de riesgo (scoring alineado, explicable, auditable)

- Tasa de aprobación dentro de ±2 pp de la política (pruebas).

- FNR ≤ 1% y FPR ≤ 5%; explicación por caso y rastro de variables/reglas 100%.

9. Transparencia en reglas de pago y condiciones

- Antes de firmar: total a pagar, calendario, costos/condiciones + confirmación explícita.

- Post-firma: 100% contratos/pagarés en carpeta digital del cliente y enviados por correo.

10. Foco comercial y admisibilidad parametrizables

- Pre-check P95 ≤ 2 s con feedback claro (aceptar/seguir o rechazo inmediato).

- Reglas/umbrales configurables sin despliegue y con bitácora de cambios.