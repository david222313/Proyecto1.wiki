# Modelo Conceptual

Este documento describe el modelo conceptual del sistema de **venta de boletas para eventos**.

## Diagrama Conceptual
<img width="578" height="348" alt="TL9DImD13BqN-X_27eMM5Y_IareyU114mOEtT2RjXivEbcoseE9_TsRwjLeyxPlalMJUsxdj3DNw9en7nXO8diHJ45XATDHQZm4cyCgTKOFW2TueMW7t4iYm6u_6eq1h0nDGtjG6dfMSiSJSwhOSMrHi8AQv7RLmCnjM5UFsiXeuadsq1A9Mox3Z0dRTdPdogZTwT19V-PDWbdUL7ZpiqWq" src="https://github.com/user-attachments/assets/33e95347-1ead-4c98-9b53-dbbc5ab877fc" />


---

## Descripción de Entidades

| Concepto | Descripción | Observaciones |
|----------|-------------|---------------|
| Evento | Representa un espectáculo programado con nombre, fecha, hora, lugar y patrocinador. | Cada evento tiene tres zonas: A, B y C. |
| Zona | Representa una localidad dentro del evento donde se distribuyen las boletas. | Zona A: 200.000 — Zona B: 100.000 — Zona C: 50.000 |
| Boleta | Representa el derecho de ingreso a un evento en una zona específica. | Puede estar disponible, reservada o pagada. |
| Comprador | Persona que adquiere las boletas. | Se identifica por número de cédula. |
| Compra | Registro de la adquisición de una o varias boletas. | Máximo 10 boletas por compra. |
| Pago | Registro del pago realizado para confirmar una compra. | Solo se permite un pago por compra. |

---

## Relaciones

| Relación | Descripción | Observaciones |
|----------|-------------|---------------|
| Evento - Zona | Relaciona un evento con sus zonas disponibles. | Relación 1:N |
| Zona - Boleta | Relaciona cada zona con las boletas que contiene. | Depende de la capacidad de la zona |
| Comprador - Compra | Relaciona el comprador con sus compras realizadas. | Un comprador puede tener varias compras |
| Compra - Pago | Relaciona la compra con su pago correspondiente | Si no hay pago en 24 horas la compra se cancela |

---

## Reglas de negocio

- Cada evento debe tener **tres zonas (A, B y C)**.
- Una compra puede contener **máximo 10 boletas**.
- Solo se permite **un pago por compra**.
- Si el pago **no se realiza en 24 horas**, la compra se cancela.
- Las boletas pueden estar en estado:
  - Disponible
  - Reservada
  - Pagada