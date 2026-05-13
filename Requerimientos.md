# 4. Requerimientos del Sistema (IEEE-830)

Los requerimientos definen las funciones y restricciones del sistema para asegurar la calidad del software de la *Librería Nazareth*.

### Documentación Completa
* [Enlace al Documento IEEE-830](https://docs.google.com/document/d/14XwB_-YBHtbZAvjG9uZe9qMHSx0mbX-b/edit)

### Requerimientos Funcionales (RF)
* *RF01:* El sistema debe permitir el registro de nuevos usuarios con nombre, email y contraseña hasheada.  
* *RF02:* El sistema debe permitir el login con email y contraseña.  
* *RF03:* El sistema debe permitir dar de alta, editar y eliminar (baja lógica) productos del inventario.  
* *RF04:* El sistema debe registrar movimientos de entrada y salida indicando cantidad, motivo y fecha.  
* *RF05:* El sistema debe mostrar un panel de alertas con los productos cuyo stock sea igual o inferior al stock mínimo configurado.  
* *RF06:* El sistema debe permitir la búsqueda de productos por nombre, marca, precio.
* *RF07:* El sistema debe generar un reporte de movimientos filtrable por rango de fechas.
* *RF08:* El sistema debe permitir exportar el reporte de movimientos a formato CSV.
* *RF09:* El sistema debe registrar log de acciones relevantes (quién, qué, cuándo).
* *RF10:* El sistema podría enviar notificaciones por email al administrador cuando haya alertas de stock.

### Requerimientos No Funcionales (RNF)
* *RNF01:* Las páginas deben cargar en menos de 3 segundos con una conexión de 10 Mbps y hasta 500 productos en el inventario.
* *RNF02:* Las contraseñas deben almacenarse con hashing bcrypt (cost factor ≥10). Las rutas protegidas deben rechazar solicitudes sin JWT válido devolviendo HTTP 401.
* *RNF03:* Un usuario sin capacitación previa debe poder registrar un movimiento de stock en menos de 3 minutos tras leer el manual de una página.
* *RNF04:* El sistema debe funcionar correctamente en Chrome 110+, Firefox 110+ y Edge 110+ tanto en desktop (1280px+) como en tablet (768px+).
* *RNF05:* El servicio debe tener una disponibilidad del 95% en horario laboral (lunes a sábado, 8:00-20:00 hs).
* *RNF06:* El código debe estar documentado con comentarios en funciones complejas y seguir la estructura de carpetas definida en el README del repositorio.
