# Modelo Conceptual

<div align="center">

![Modelo Conceptual](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuNBAJrBGjLDmpCbCJbMmKiX8pSd9vt98pKi1IW80)

</div>

## Diagrama
```plantuml
@startuml ModeloConceptual
skinparam classAttributeIconSize 0
skinparam classBorderColor #2d6cdf
skinparam classBackgroundColor #1c2333
skinparam classFontStyle bold
skinparam ArrowColor #58a6ff
skinparam linetype ortho

class Evento {
  nombre
  fecha
  hora
  lugar
  patrocinador
}
class Zona {
  nombre
  precio
  cantidadBoletas
}
class Boleta {
  numero
  estado
}
class Comprador {
  nombre
  identificacion
}
class Compra {
  fechaReserva
  estado
}
class Pago {
  numeroComprobante
  valorPagado
  metodoPago
}

Evento "1" -- "1..*" Zona    : tiene >
Zona   "1" -- "0..*" Boleta  : contiene >
Comprador "1" -- "0..*" Compra : realiza >
Compra "1" -- "1..10" Boleta  : reserva >
Compra "1" -- "0..1"  Pago    : registra >
@enduml
` ` `  ← quita los espacios entre ` al pegar

---

## Diccionario de Conceptos

| Concepto | Descripción | Observaciones |
|---|---|---|
| Evento | Espectáculo programado con nombre, fecha, hora, lugar y patrocinador. | Cada evento debe tener tres zonas: A, B y C. |
| Zona | Localidad dentro del evento donde se distribuyen las boletas. | Zona A: $200.000 – Zona B: $100.000 – Zona C: $50.000 |
| Boleta | Derecho de ingreso a un evento en una zona específica. | Puede estar disponible, reservada o pagada. |
| Comprador | Persona que adquiere boletas. | Se identifica por número de cédula. |
| Compra | Registro de adquisición de una o varias boletas. | Máximo 10 boletas. Se cancela si no se paga en 24 horas. |
| Pago | Registro del pago realizado para confirmar una compra. | Solo 1 pago por compra. Debe coincidir con el valor total. |
| Evento–Zona | Relaciona un evento con sus zonas disponibles. | Relación uno a muchos (1:N). |
| Zona–Boleta | Relaciona cada zona con las boletas que contiene. | La cantidad depende de la capacidad definida. |
| Comprador–Compra | Relaciona al comprador con las compras realizadas. | Un comprador puede tener varias compras. |
| Compra–Pago | Relaciona la compra con su respectivo pago. | Si no hay pago en 24h, la compra se cancela y las boletas se liberan. |

---

## Reglas de Negocio

- ⏱ La compra se cancela automáticamente si no se paga en **24 horas**.
- 🎫 Máximo **10 boletas** por compra.
- 💳 Solo **1 pago** por compra y debe ser exactamente el valor total.
- 🆔 El comprador se identifica por **número de cédula**.
- 🗺 Cada evento tiene obligatoriamente zonas **A, B y C**.
```

**Pasos para aplicarlo:**

1. Ve a tu wiki → página `_Sidebar` → pega el primer bloque de código
2. Crea una **nueva página** llamada `Modelo conceptual`
3. Pega el segundo bloque en esa página
4. Guarda ambas páginas

> ⚠️ El bloque `plantuml` solo renderiza si tu repositorio tiene habilitado un plugin de PlantUML (como `mermaid` está habilitado por defecto en GitHub, PlantUML **no lo está**). Si no funciona, puedes generar la imagen en [plantuml.com](https://www.plantuml.com/plantuml/uml/) y subir la imagen al repo, luego referenciarla con `![](ruta/imagen.png)`.