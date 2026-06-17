# 📖 Historias de Usuario (Backlog)

A continuación se listan las historias de usuario que guían el desarrollo del sistema. Cada HU está registrada como un Issue en GitHub con sus criterios de aceptación.

## HU-01 
Como visitante del sitio quiero ver una landing page con información del sistema y un formulario de inicio de sesión para conocer la plataforma y autenticarme.

### Criterios de aceptación:
- La landing page muestra el nombre del sistema y una breve descripción.
- Existe un formulario de login con campos de email y contraseña.
- Hay un botón "Iniciar sesión" que valida los campos.


## HU-02
Como usuario delsistema quiero poder registrar productos con nombre, descripción, código de barras, precio de costo, precio de venta, stock, rubro y marca para mantener actualizado el catálogo.

### Criterios de aceptación:
- El formulario de carga valida campos obligatorios.
- Los textos se estandarizan a mayúsculas y sin tildes.
- Si el código de barras ya existe, se actualiza el producto en lugar de duplicarlo.


## HU-03 
Como usuario del sistema quiero poder iniciar sesión con mi email y contraseña para acceder al panel correspondiente a mi rol (Administrador o Empleado).

### Criterios de aceptación:
- El login acepta email, no username.
- Se genera un token JWT con vigencia de 30 minutos.
- Si las credenciales son incorrectas, se muestra un mensaje de error.
- Un usuario ya logueado no puede acceder a /login (es redirigido al home).


## HU-04 
Como administrador quiero poder gestionar los usuarios del sistema (crear, editar, eliminar) para controlar quién tiene acceso y con qué rol.

### Criterios de aceptación:
- Solo el rol Administrador puede acceder a la pantalla de Gestionar Equipo.
- Se puede crear un nuevo usuario con username, email, contraseña y rol.
- Al editar, la contraseña es opcional (si se deja vacía, se conserva la actual).
- La eliminación muestra un modal de confirmación.
- Un administrador no puede eliminarse a sí mismo.


## HU-05
Como usuario del sistema quiero poder cargar productos masivamente desde un archivo Excel para migrar mi inventario existente sin tener que cargarlos uno por uno.

### Criterios de aceptación:
- El archivo debe tener una hoja llamada PRODUCTOS.
- Las columnas esperadas son: PRODUCTO, RUBRO, MARCA, CODIGO, PRECIO COMPRA, PRECIO VENTA, STOCK.
- Los textos se estandarizan automáticamente.
- Si un producto ya existe (por código de barras o por nombre + rubro), se actualiza en lugar de duplicarse.
- Se muestra un mensaje con la cantidad de productos creados y actualizados.


## HU-06 
Como usuario del sistema quiero buscar y filtrar productos en el catálogo por nombre, código de barras, rubro y marca para encontrar rápidamente lo que necesito.

### Criterios de aceptación:
- El buscador principal busca por nombre, código, rubro y marca.
- Los filtros de rubro y marca muestran sugerencias automáticas basadas en los productos existentes.
- Los filtros se pueden combinar entre sí y con el buscador principal.
- Cada filtro tiene un botón para limpiarlo.

## HU-07 
Como usuario del sistema quiero escanear el código de barras de un producto con la cámara de mi celular para cargarlo automáticamente en el formulario o en el buscador.

### Criterios de aceptación:
- El escáner se abre en un modal con la cámara del dispositivo.
- Al detectar un código, se carga automáticamente en el campo correspondiente.
- Si la cámara no está disponible o el permiso es denegado, se muestra un mensaje descriptivo.
- La cámara se libera inmediatamente después de una lectura exitosa o al cerrar el modal.


## BACKLOG (Próximos Sprints)
HU-08: Como empleado quiero registrar ventas de productos para que el stock se descuente automáticamente y quede un registro de cada transacción.  
HU-09: Como administrador quiero aplicar aumentos masivos por rubro, marca o individualmente para actualizar los precios de venta de forma eficiente.  
HU-10: Como administrador quiero ver un panel con estadísticas de ventas (diarias, semanales, mensuales) para tomar decisiones informadas sobre el negocio.