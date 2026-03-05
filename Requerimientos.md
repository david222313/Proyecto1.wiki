# Requerimientos del Sistema

Deivid - edited just now · **1 revisión**

| Código | Descripción | Rol | Usuario Funcional |
|--------|-------------|-----|-------------------|
| **RQ-01** | Como usuario quiero crear un evento con hora, nombre del evento, fecha, lugar y patrocinador del evento, número de boletas y número de boletas por cada una de las 3 ubicaciones. Zona A: su precio es de 200, Zona B: su precio es de 100, Zona C: su precio es de 50. | @Deivid | Administrador |
| **RQ-02** | Como usuario quiero comprar boletas para un evento. Los datos requeridos son: nombre del evento, identificación de la zona, y número de boletas y también deberá permitirme seleccionar el método de pago (tarjeta de crédito, débito o PSE). Puedo comprar boletas de diferentes zonas, pero máximo puedo comprar 10. Dentro del registro de la compra debe digitar nombre e identificación del comprador (cédula). Las boletas deben mantenerse reservadas para el usuario hasta 24 horas, si pasa ese tiempo deben quedar libres. (Para eso se usará un archivo de propiedades). | @Deivid | Usuario |
| **RQ-03** | Como usuario quiero reportar el pago de las boletas reservadas para lo cual debe solicitarme mi número de identificación y si existe en el sistema permitirme registrar el número de comprobante. Si el valor pagado concuerda con el valor de las boletas, las boletas se le registrarán al comprador. | @Deivid | Usuario |
| **RQ-04** | Como usuario quisiera ver el listado de las compras de las boletas de los eventos que yo he realizado y ver su estado: nombre del evento, número de boletas compradas, ubicaciones (Ejemplo: K11), valor que se debe pagar, el estado (reservada, pagada o cancelado por no pago), fecha del evento. Ordenadas por fecha la más reciente. | @Deivid | Usuario |
| **RQ-05** | Como usuario quisiera ver la lista de los eventos disponibles, con la fecha del evento, nombre del evento y boletas disponibles por zona (localidad) y desde ahí poder redirigir a la reserva de las boletas. | @Deivid | Usuario |

---
