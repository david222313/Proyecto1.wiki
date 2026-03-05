# Requerimientos del Sistema

Deivid - edited just now · **1 revisión**

| Código | Descripción | Rol | Usuario Funcional |
|--------|-------------|-----|-------------------|
| **RQ-01** | El sistema debe permitir al administrador crear un nuevo evento registrando la siguiente información: nombre del evento, fecha, hora, lugar, patrocinador y distribución de boletas por zona (Zona A: 200 boletas, Zona B: 100 boletas, Zona C: 50 boletas). | @Deivid | Administrador |
| **RQ-02** | El sistema debe permitir al usuario registrado y autenticado realizar la compra de boletas para un evento, ingresando: evento seleccionado, zona (A, B o C), número de boletas (máximo 10), nombre del comprador y número de identificación. El usuario puede comprar boletas de diferentes zonas en una misma transacción. | @Deivid | Usuario |
| **RQ-03** | El sistema debe cambiar el estado de las boletas a "Reservado" por un período de 24 horas después de la solicitud de compra. Este tiempo debe ser configurable mediante un archivo de propiedades del sistema. Si el pago no se reporta dentro de ese período, el sistema debe liberar automáticamente las boletas. | @Deivid | Usuario |
| **RQ-04** | El sistema debe permitir al usuario reportar el pago de sus boletas reservadas ingresando: número de identificación del comprador y número de comprobante de pago. El sistema debe verificar que el usuario exista y que el valor pagado coincida con el valor de las boletas reservadas, cambiando el estado a "Pagadas" si todo está correcto. | @Deivid | Usuario |
| **RQ-05** | El sistema debe permitir al usuario autenticado consultar el historial de todas sus compras, mostrando: nombre del evento, número de boletas, ubicaciones, valor total, estado (Reservada, Pagada, Cancelada por no pago) y fecha del evento. Las compras deben mostrarse ordenadas de la más reciente a la más antigua. | @Deivid | Usuario |
| **RQ-06** | El sistema debe mostrar a los usuarios un listado de todos los eventos disponibles con fecha futura, incluyendo: nombre del evento, fecha y boletas disponibles por zona (A, B y C). Desde esta vista el usuario debe poder redirigirse al proceso de reserva de boletas. | @Deivid | Usuario |
| **RQ-07** | El sistema debe permitir al administrador modificar los datos de un evento existente (nombre, fecha, hora, lugar, patrocinador) en caso de ser necesario. | @Deivid | Administrador |
| **RQ-08** | El sistema debe permitir al administrador cancelar un evento, lo que implica liberar todas las boletas reservadas y notificar a los compradores afectados. | @Deivid | Administrador |
| **RQ-09** | El sistema debe permitir buscar eventos disponibles utilizando una parte del nombre del evento. | @Deivid | Usuario |
| **RQ-10** | El sistema debe permitir buscar compras realizadas utilizando el nombre del comprador o número de identificación. | @Deivid | Usuario |

---

## Análisis de Requerimientos

### Análisis RQ-01: Crear Evento
- **Validaciones:** El sistema debe validar que la fecha del evento sea futura, que las cantidades de boletas sean números positivos y que la suma de boletas por zona no exceda la capacidad total del evento.
- **Persistencia:** Los datos del evento deben almacenarse en una base de datos con estructura normalizada.
- **Seguridad:** Solo los usuarios con rol de administrador pueden acceder a esta funcionalidad.

### Análisis RQ-02: Comprar/Reservar Boletas
- **Validaciones:** Verificar que el evento exista, que la zona seleccionada tenga disponibilidad, que el número de boletas solicitadas no supere el máximo permitido (10) ni el disponible en la zona.
- **Regla de negocio:** Un usuario puede comprar boletas de múltiples zonas en una misma transacción.
- **Persistencia:** Registrar la transacción con estado inicial "Reservado" y timestamp de la reserva.

### Análisis RQ-03: Reserva Temporal y Liberación Automática
- **Proceso batch:** Implementar un proceso programado (cron job) que ejecute cada hora la verificación de reservas vencidas.
- **Configuración:** El tiempo de reserva debe leerse desde un archivo de propiedades para facilitar su modificación sin recompilar.
- **Acciones:** Al liberar boletas, incrementar el stock disponible de la zona correspondiente.

### Análisis RQ-04: Reportar Pago
- **Validaciones:** Verificar que exista una reserva activa asociada al número de identificación y que el valor pagado coincida con el valor total calculado (precio por zona * cantidad de boletas).
- **Actualización:** Cambiar el estado de las boletas a "Pagadas" y registrar el número de comprobante y fecha de pago.

### Análisis RQ-05: Consultar Compras Realizadas
- **Filtros:** El historial debe mostrar solo las compras del usuario autenticado.
- **Ordenamiento:** Aplicar ordenamiento descendente por fecha de compra o fecha del evento.
- **Visualización:** Incluir indicadores visuales para diferenciar los estados (Reservada, Pagada, Cancelada).

### Análisis RQ-06: Listar Eventos Disponibles
- **Filtros:** Mostrar únicamente eventos con fecha futura y que tengan al menos una boleta disponible en alguna zona.
- **Cálculo en tiempo real:** La disponibilidad debe calcularse restando las boletas vendidas y reservadas del total configurado por zona.
- **UX:** Incluir un botón o enlace "Comprar" que redirija al proceso de reserva.

### Análisis RQ-07: Modificar Evento
- **Restricciones:** No se debe permitir modificar la fecha de un evento si ya existen compras o reservas asociadas.
- **Auditoría:** Registrar quién realizó la modificación y cuándo.

### Análisis RQ-08: Cancelar Evento
- **Impacto:** Al cancelar un evento, todas las reservas activas deben liberarse y las compras pagadas deben marcarse para devolución (proceso externo).
- **Notificación:** Enviar notificación por correo electrónico a todos los compradores afectados.

### Análisis RQ-09: Buscar Eventos
- **Búsqueda:** Implementar búsqueda por coincidencia parcial en el nombre del evento (LIKE %texto% en SQL o equivalente).
- **Resultados:** Mostrar los eventos que coincidan con el criterio de búsqueda, ordenados por fecha.

### Análisis RQ-10: Buscar Compras
- **Búsqueda:** Permitir búsqueda por nombre del comprador o número de identificación.
- **Acceso:** Solo el administrador puede buscar compras de cualquier usuario; los usuarios regulares solo ven sus propias compras.
| **RN-05** | El administrador puede crear, modificar o cancelar eventos en cualquier momento. |
| **RN-06** | La cancelación de un evento implica la devolución automática del dinero a los compradores (gestión externa al sistema). |