# Requerimientos del Sistema

Deivid - edited just now · **1 revisión**

| Código | Descripción | Rol | Usuario Funcional |
|--------|-------------|-----|-------------------|
| **RQ-01** | Como usuario quiero crear un evento con hora, nombre evento, fecha, lugar y patrocinador del evento, número de boletas y número de boletas por cada una de las 3 ubicaciones. Zona A: 200, Zona B: 100, Zona C: 50. | @Deivid | Administrador |
| **RQ-02** | Como usuario quiero comprar boletas para un evento. Los datos requeridos son: nombre del evento, identificación de la zona, y número de boletas. Debe permitirme seleccionar el método de pago (tarjeta de crédito, débito o PSE). Puedo comprar boletas de diferentes zonas, pero máximo 10 por compra. Dentro del registro de la compra debe digitar nombre e identificación del comprador (cédula). Las boletas deben mantenerse reservadas para el usuario hasta 24 horas, si pasa ese tiempo deben quedar libres (archivo de propiedades). | @Deivid | Usuario |
| **RQ-03** | Como usuario quiero reportar el pago de las boletas reservadas. El sistema debe solicitarme mi número de identificación y si existo en el sistema, permitirme registrar el número de comprobante. Si el valor pagado concuerda con el valor de las boletas, estas se le registrarán al comprador. | @Deivid | Usuario |
| **RQ-04** | Como usuario quisiera ver el listado de las compras de las boletas de los eventos que yo he realizado y ver su estado: nombre del evento, número de boletas compradas, ubicaciones (Ejemplo: K11), valor que se debe pagar, el estado (reservada, pagada o cancelada por no pago), fecha del evento. Ordenadas por fecha la más reciente. | @Deivid | Usuario |
| **RQ-05** | Como usuario quisiera ver la lista de los eventos disponibles, con la fecha del evento, nombre del evento y boletas disponibles por zona (localidad) y desde ahí poder redirigir a la reserva de las boletas. | @Deivid | Usuario |

---

## Análisis de Requerimientos

### Análisis RQ-01: Crear Evento
- **Validaciones:** El sistema debe validar que la fecha del evento sea futura, que el número total de boletas sea positivo y que la suma de boletas por zona (A:200, B:100, C:50) no supere la capacidad total del evento.
- **Persistencia:** Almacenar en base de datos: nombre, fecha, hora, lugar, patrocinador, total boletas, y distribución por zona.
- **Seguridad:** Solo usuarios con rol de administrador pueden acceder a esta funcionalidad.

### Análisis RQ-02: Comprar/Reservar Boletas
- **Validaciones:** Verificar que el evento exista, que la zona seleccionada tenga disponibilidad, que el número de boletas solicitadas no supere el máximo permitido (10) ni el disponible en la zona.
- **Regla de negocio:** Un usuario puede comprar boletas de múltiples zonas en una misma transacción.
- **Métodos de pago:** Tarjeta de crédito, tarjeta débito y PSE (integración con pasarela de pagos).
- **Reserva temporal:** Las boletas pasan a estado "Reservado" por 24 horas. El tiempo debe ser configurable desde un archivo de propiedades.

### Análisis RQ-03: Reportar Pago
- **Validaciones:** Verificar que exista una reserva activa asociada al número de identificación ingresado.
- **Cálculo:** Validar que el valor pagado coincida con el valor total de las boletas reservadas (precio por zona * cantidad de boletas).
- **Actualización:** Cambiar el estado de las boletas a "Pagadas" y registrar el número de comprobante y fecha de pago.

### Análisis RQ-04: Consultar Compras Realizadas
- **Filtros:** El historial debe mostrar solo las compras del usuario autenticado.
- **Visualización:** Mostrar nombre del evento, número de boletas, ubicaciones (ejemplo: K11), valor total, estado (Reservada, Pagada, Cancelada por no pago) y fecha del evento.
- **Ordenamiento:** Las compras deben mostrarse ordenadas por fecha, de la más reciente a la más antigua.

### Análisis RQ-05: Listar Eventos Disponibles
- **Filtros:** Mostrar únicamente eventos con fecha futura.
- **Cálculo en tiempo real:** La disponibilidad por zona debe calcularse restando las boletas vendidas y reservadas del total configurado por zona (A:200, B:100, C:50).
- **UX:** Incluir un botón o enlace "Reservar" o "Comprar" que redirija al proceso de compra (RQ-02).

---

## Reglas de Negocio

| Código | Descripción |
|--------|-------------|
| **RN-01** | Un usuario no puede comprar más de 10 boletas por transacción. |
| **RN-02** | Las boletas reservadas tienen un tiempo máximo de 24 horas para ser pagadas; después de este tiempo se liberan automáticamente. |
| **RN-03** | Una vez las boletas están pagadas, no se aceptan devoluciones ni cambios de zona. |
| **RN-04** | Un usuario puede comprar boletas de diferentes zonas (A, B, C) en una misma transacción. |
| **RN-05** | El administrador puede crear eventos en cualquier momento, con la distribución fija de 200, 100 y 50 boletas por zona. |