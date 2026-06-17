# Requerimientos del Sistema (IEEE-830)

Los requerimientos definen las funciones y restricciones del sistema para asegurar la calidad del software de la *Librería Nazareth*.

### Documentación Completa
* [Enlace al Documento IEEE-830](https://docs.google.com/document/d/1N76YD0HSm_vWh4ksRFyyYSMxN-pXftJXXIFKDLIhgxo/edit?tab=t.343cldw2go0p)

### Requerimientos Funcionales (RF)

| ID | Nombre | Descripción | Prioridad | Estado | Módulo |
|:---|:---|:---|:---:|:---:|:---|
| **RF-01** | **Registro de productos** | El sistema debe permitir registrar productos con nombre, descripción, precio de costo, precio de venta, marca, rubro y stock disponible. | **Alta** | ✅ Implementado | Catálogo |
| **RF-02** | **Escaneo de código de barras** | El sistema debe permitir cargar y buscar productos escaneando el código de barras con la cámara del dispositivo móvil. | **Alta** | ✅ Implementado | Catálogo |
| **RF-03** | **Búsqueda y filtros de productos** | El sistema debe ofrecer un buscador por nombre o código y filtros por rubro y marca, con sugerencias automáticas. | **Alta** | ✅ Implementado | Catálogo |
| **RF-04** | **Carga masiva desde Excel** | El sistema debe permitir cargar productos desde un archivo Excel para migrar el inventario existente. | **Alta** | ✅ Implementado | Catálogo |
| **RF-05** | **Gestión de usuarios** | El sistema debe permitir al administrador crear, editar y eliminar usuarios del sistema, asignándoles un rol (Administrador o Empleado). | **Alta** | ✅ Implementado | Usuarios |
| **RF-06** | **Actualización masiva de precios** | El sistema debe permitir actualizar el precio de uno o varios productos simultáneamente, aplicando porcentaje a una selección o categoría completa. | **Alta** | Pendiente | Catálogo |
| **RF-07** | **Registro de ventas** | El sistema debe registrar cada venta, descontando el stock de los productos vendidos automáticamente y generando un comprobante con fecha, productos y total. | **Alta** | Pendiente | Ventas |

### Requerimientos No Funcionales (RNF)

| ID | Nombre | Descripción | Categoría | Criterio de aceptación |
|:---|:---|:---|:---|:---|
| **RNF-01** | **Usabilidad** | La interfaz debe ser intuitiva y simple, orientada a usuarios sin formación técnica. | Usabilidad | Un trabajador nuevo debe poder operar el sistema sin asistencia en menos de 10 minutos. |
| **RNF-02** | **Rendimiento** | Las búsquedas y filtros deben devolver resultados de forma rápida incluso con catálogos grandes. | Rendimiento | Resultados de búsqueda en menos de 2 segundos con un catálogo de hasta 5.000 productos. |
| **RNF-03** | **Compatibilidad móvil** | El sistema debe funcionar correctamente en dispositivos móviles para habilitar el escaneo de códigos de barras. | Portabilidad | Funcionalidad completa verificada en Android 10+ y iOS 14+ usando Chrome y Safari. |
| **RNF-04** | **Seguridad** | Las credenciales de los usuarios deben almacenarse de forma segura y la autenticación debe usar tokens JWT. | Seguridad | Las contraseñas se almacenan con hash PBKDF2. Los tokens expiran a los 30 minutos. Las peticiones no autenticadas reciben 401. |