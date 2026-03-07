# HU01 – Crear evento

**Autor:** @Deivid  
**Última actualización:** hoy

### Descripción
Como organizador de eventos quiero crear un nuevo evento en la plataforma ingresando todos sus datos para que los usuarios puedan verlo y comprar entradas. Los datos requeridos son nombre del evento, fecha, hora, lugar, patrocinador, número total de boletas y la cantidad de boletas para cada zona A, B y C con sus precios respectivos.

### Criterios de aceptación
- El nombre del evento es obligatorio.
- La fecha debe ser posterior al día actual.
- La hora, el lugar y el patrocinador no pueden estar vacíos.
- El número total de boletas debe ser un número entero positivo mayor a cero.
- Las cantidades para las zonas A, B y C deben ser números enteros no negativos.
- La suma de las boletas de las tres zonas debe ser igual al número total de boletas.
- Los precios por zona son fijos: Zona A $200.000, Zona B $100.000, Zona C $50.000.
- Una vez guardado el evento debe aparecer en el listado público de eventos.
- Si ocurre un error al guardar se debe mostrar un mensaje claro y conservar los datos ingresados.

### Ejemplo de uso
- Nombre del evento: Noche de Salsa
- Fecha: 2025-12-31
- Hora: 21:00
- Lugar: Centro de Convenciones
- Patrocinador: Ron Viejo de Caldas
- Total boletas: 350
- Zona A: 200 boletas
- Zona B: 100 boletas
- Zona C: 50 boletas

### Evaluación con criterios INVEST

| Criterio | Estado | Observaciones |
|----------|--------|---------------|
| Independiente | Sí | No depende de otras historias para su desarrollo. |
| Negociable | Sí | Los precios de zona son fijos pero la distribución puede ajustarse. |
| Valiosa | Sí | Permite ofrecer nuevos eventos a los usuarios. |
| Estimable | Sí | Su tamaño es L y se puede estimar con precisión. |
| Pequeña | Sí | Puede completarse dentro de un sprint. |
| Testeable | Sí | Cada validación puede probarse de forma independiente. |