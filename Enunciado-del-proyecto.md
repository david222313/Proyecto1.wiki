# Sistema de Boletería para Eventos

## Descripción del Proyecto

Deivid es un apasionado organizador de eventos que ha dedicado los últimos años a coordinar conciertos, conferencias y obras de teatro en su ciudad. Con el crecimiento de su emprendimiento, se ha enfrentado a un problema recurrente: la gestión manual de la venta de boletos se ha vuelto caótica e ineficiente. Constantemente pierde el control de cuántas entradas ha vendido, qué zonas están disponibles y, lo peor de todo, ha tenido problemas con sobreventa de boletos en eventos importantes, generando molestias en los asistentes y dañando su reputación. Para solucionar este problema, un colega le recomendó desarrollar un sistema digital que le permita automatizar y controlar todo el proceso de boletería.

Deivid necesita una plataforma donde él y su equipo puedan crear y gestionar eventos de manera sencilla. Para cada evento, requiere almacenar información como el nombre, fecha, hora, lugar y patrocinador. Además, necesita configurar la disponibilidad de boletas por zonas, con cantidades específicas para cada una: el precio sera 200 por boletas para la zona A, 100 para la zona B y 50 para la zona C**. La idea es que el sistema le permita crear nuevos eventos en cualquier momento, pero también debe poder modificar sus datos o incluso cancelar eventos si las circunstancias lo requieren.

Cuando los asistentes acceden al sistema, Deivid quiere que puedan ver un listado claro de todos los eventos disponibles, con información actualizada de cuántas boletas quedan en cada zona (**RF-05: Listar Eventos Disponibles**). Desde esta vista, los usuarios deben poder seleccionar un evento e iniciar el proceso de compra. Para cada compra, el sistema debe registrar el nombre del comprador, su número de identificación, la zona seleccionada y la cantidad de boletas (con un máximo de 10 por compra). Los usuarios pueden comprar boletas de diferentes zonas en una misma transacción (**RF-02: Comprar Boletas**).

Una vez que el usuario realiza la solicitud de compra, las boletas deben quedar en estado **"reservado" durante 24 horas**. Este tiempo debe ser configurable mediante un archivo de propiedades del sistema. Si el pago no se reporta dentro de ese período, el sistema debe liberar automáticamente las boletas para que estén disponibles nuevamente para otros compradores (**RF-02: Condiciones**).

Deivid también necesita que los usuarios puedan reportar sus pagos. Para ello, el sistema debe permitir ingresar el número de identificación del comprador y el número de comprobante de pago. El sistema debe verificar que el usuario exista y que el valor pagado coincida con el valor de las boletas reservadas, cambiando el estado de las boletas a **"pagadas"** si todo está correcto (**RF-03: Reportar Pago**).

Para mantener informados a los asistentes, Deivid quiere que cada usuario pueda consultar el historial de sus compras, viendo detalles como el nombre del evento, número de boletas compradas, ubicaciones específicas, valor total, estado de la compra (**Reservada, Pagada o Cancelada por no pago**) y fecha del evento. Todo esto debe mostrarse ordenado de la compra más reciente a la más antigua (**RF-04: Consultar Compras Realizadas**).

Con toda esta información, Deivid quisiera que el sistema le permita hacer las siguientes búsquedas y consultas:

- Buscar eventos disponibles utilizando una parte del nombre del evento.
- Consultar la disponibilidad de boletas por zona para un evento específico.
- Buscar compras realizadas utilizando el nombre del comprador o número de identificación.
- Visualizar reportes de ventas totales por evento y por zona.