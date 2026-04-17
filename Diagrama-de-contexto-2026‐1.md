# Diagrama de contexto - Hito 2

## Actores

* **Cliente**: Persona natural que solicitará el crédito de consumo.
* **Servicio de Autenticación e Identidad**: Entidad externa encargada de validar la identidad del usuario.
* **Servicio de Información Crediticia**: Organismo que provee antecedentes financieros y comerciales para el cálculo de riesgo.
* **Servicio de escaneo de documentos**: Sistema que escanea y extrae datos de documentos para automatizar el llenado de formularios.
* **Servicio de Firma Digital**: Entidad certificadora encargada de validar legalmente contratos y pagarés de forma electrónica.
* **Entidad Financiera y Pasarela de Pagos**: Institución que gestiona el desembolso del préstamo y el recaudo de cuotas online.
* **Servicio de Notificaciones**: Medio digital para el envío de comprobantes, alertas de cobranza y avisos de campaña.

---

## Diccionario de Acciones

### Interacción: Cliente ↔ Sistema
* **Solicitud / Uso de servicios (Hacia Sistema)**:
    * Ingreso de parámetros para simulación manual (monto y plazo).
    * Gestión y actualización de antecedentes en el Perfil Financiero (renta, antigüedad, deuda).
    * Carga de documentos y envío para proceso de escaneo.
    * Selección de cuotas específicas para el pago de compromisos vigentes.
* **Resultados de servicios (Desde Sistema)**:
    * Entrega de resultados: incluye monto óptimo sugerido, plazo recomendado e indicador de probabilidad de aprobación.
    * Visualización de datos autocompletados mediante escaneo para validación del usuario.
    * Entrega de comprobantes de abono inmediato y recibos de pago de cuotas.

---
# Diagrama de contexto

<img width="771" height="723" alt="image" src="https://github.com/user-attachments/assets/687f51f2-7f28-4bda-a5f6-56db989cb60a" />





