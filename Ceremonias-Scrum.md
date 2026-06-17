# 🤝 Ceremonias Scrum

Para este proyecto de la Librería Nazareth, seguimos el marco de trabajo Scrum con las siguientes ceremonias:

* *Sprint Planning:* Definimos las tareas prioritarias del backlog al inicio de cada semana.
* *Daily Meet:* Reuniones breves de sincronización para comentar qué hicimos, qué haremos y si hay bloqueos.
* *Sprint Review:* Presentación de los incrementos de código (Frontend/Backend) al equipo.
* *Sprint Retrospective:* Espacio de reflexión para mejorar nuestros procesos de comunicación y desarrollo.

## Indice de Sprints
1. [Sprint 0](#Sprint-0)
2. [Sprint 1](#Sprint-1)
3. [Sprint 2](#Sprint-2)
4. [Post Sprint-2](#Post-Sprint-2)

***

## SPRINT 0
### PLANNING
FECHA: 11/04/2026

Formamos un nuevo grupo con 6 integrantes. Definimos los canales de comunicación oficiales (DiscorD) y la frecuencia de los sincronizaciones.

Decidimos la metodología de trabajo interna (Scrum con sprints de dos semanas) y alineamos las expectativas de disponibilidád horaria del equipo.

Se creó una nueva organización, repositorio y proyecto en GitHub, configurando la rama main, la rama develop y las reglas de protección para la integración de código (Pull Requests con revisión de pares).

Dividimos tareas para realizar el relevamiento inicial de requerimientos, la investigación del stack tecnológico y el armado del tablero Kanban (Backlog inicial).

### REUNIONES DE EQUIPO
22/03 – Creación del grupo
* Participantes: todos los integrantes
* Temas: organización inicial y asignación de roles

11/04 – Reunión con el cliente
* Participantes: equipo + cliente
* Temas: detección del problema y necesidades del negocio

12/04 – Reunión del equipo
* Participantes: todos los integrantes
* Temas: definición de la solución y planificación del desarrollo

### SPRINT RETROSPECTIVE
* ¿Qué funcionó bien?: buena comunicación interna y proactividad para resolver bloqueos técnicos. El uso de Git y GitHub para la organización del repositorio fue prolijo desde el primer día.

* ¿Qué no funcionó tan bien?: retraso en el tiempo de configuración inicial de los entornos locales, lo que retrasó el inicio del código.

* Aprendizaje: Es clave documentar los pasos de instalación (README.md) al inicio para que todo el equipo trabaje sobre la misma base.

Acciones de mejora para el próximo Sprint: Establecer daylis más cortas y refinar los criterios de aceptación de las tareas antes de empezar a desarrollarlas.

### SPRINT REVIEW
Durante este sprint se realizaron los siguientes incrementos:
1. Logramos realizar la instalación por igual de las dependencias 
2. realizar una landing page 
3. Documentación inicial completa 
4. Organizacion y gestion colaborativa en github

### FEEDBACK
Programación II:
Proyecto inicial en Django Rest Framework. Logrado Configurar las dependencias. Logrado Modelo inicial y un endpoint de prueba (DB). Logrado, pero... que tutorioal siguieron???? porque RENDER? ViewSet vs APIView funciona pero URLS mal implementado Utilizar .env y .env_ejemplo. Logrado

Programación Web II:
Proyecto Inicial Angular. Logrado. Se aconseja no utilizar SSR. Landing Page (componente raíz). Logrado.

Evidencia implementación de componentes: header, footer, hero e info. Se sugiere pensar en una estructura de carpetas para los componentes para su fácil ubicación dado que al final del proyecto serán muchos los componentes. Nota. Tienen configurado el SSR (Requiere más configuración para trabajar las rutas, lazy loading y demás funcionalidades). Se sugiere sacar esta funcionalidad.
Desarrollo de Software:

Descripción proyecto: Logrado. Instrucciones de instalación: Logrado. Uso básico en ejecución backEnd/FrontEnd: Logrado. Lista de requerimientos: Reveer criterio de aceptación. Chequear la categoría con el tipo de requerimiento. Repositorio en Git. Van a entregar un repositorio por cada versión??? Revisar


***


## SPRINT 1
### PLANNING
FECHA 03/05/2026
* Revisión del Sprint anterior
* Lectura y comprensión del enunciado de la evidencia n°2
* Aclarar puntos para trabajar mejor
* Se subdivide el grupo para trabajar FrontEnd y Backend

### REUNIONES DE EQUIPO
04/05 – Documentación
* Participantes: Claudia y Ana
* Temas: empezar a redactar la información para completar la documentación pedida para el sprint 1.

05/05 – Reunión con el cliente
* Participantes: Ana y Claudia
* Temas: Empezar a trabajar en la base de datos para completar los requerimientos del Sprint 1

05/05 - Reunión Integrantes
* Participantes: Gabriel, Franco
* Temas: Arquitectura con Angular Frontend (Home, Dashboard, Quiénes somos) tareas a desarrollar, elección de estilos, creación de componentes.

07/05 – Reunión Integrantes
* Participantes:Ana, Claudia
* Temas: Correcciones y creación del CRUD. DER y Modelo Relacional.

09/05 - Reunión Integrantes
* Participantes: Jesica, Sofia
* Temas: Revisión de Documentación, Trello y Wiki, especificaciones en Desarrollo de Software.

10/05 Reunión Integrantes
* Participantes: Gabriel, Franco
* Temas: Frontend, revisión del login, home y about. Correcciones y pautas de trabajo.

11/05 Reunión Integrantes
* Participantes: Todos los integrantes.
* Tema: Revisión de la tarea antes de la entrega.

13/05 Reunión Integrantes
* Participantes: Ana y Clau
* Temas: Deploy en netlify. Frontend: Form de carga de productos

20/05 Reunión Integrantes
* Participantes: Ana y Clau
* Temas: menú básico principal y formulario de carga de productos

### SPRINT RETROSPECTIVE
* Qué funcionó bien?: Se mantiene la comunicación grupal y la proactividad en la división de tareas.
* ¿Qué no funcionó tan bien?: Al ser una nueva arquitectura de trabajo costó la implementación de las funcionalidades requeridas.
* Aprendizaje:en la división de trabajo se hace indispensable la reunión grupal para la retroalimentación de las tareas realizadas.
* Acciones de mejora para el próximo Sprint: Planeación de las daylis con mayor flexibilidad horaria.

### SPRINT REVIEW
Durante este sprint se realizaron los siguientes incrementos:

Backend:
* Configuración inicial de Django Rest Framework.
* Modelos creados: Marca, Producto, Rubro.
* Endpoints básicos de prueba.
* Archivo requirements.txt con dependencias.
* Uso de .env para variables de entorno (con ejemplo).

Frontend:
* Proyecto Angular con estructura de carpetas modular.
* Componentes: Home, Dashboard(no funcional todavia), Quiénes somos.
* Sistema de ruteo funcional (navegación, ruta por defecto).
* Data binding y control de flujo implementados.
* Buenas prácticas de HTML y CSS aplicadas.

### FEEDBACK
Programación II:

Diagrama Entidad-Relación (DER). En Proceso. Falta Cardinalidad, Hay Relación a Relación, debe ser Relación a Entidad.
Modelo Relacional. En Proceso. No se sabe por la falta de cardinalidad, pero se estima de muchos a muchos, en ese caso falta tabla intermedia. Podria estar faltando Tablas.
Script de la DB MySQL. En Proceso. No existe relación entre Usuario y Producto, que están evidenciados en DER y MR
Django modelo. En Proceso. Esta faltando tablas (ademas de intermedias), las existentes son correctas.
Django serializadores. Logrado. 
Django endpoints / rutas locales (CRUD completas). En Proceso. Solo Marca, Producto y Rubro. La de Usuario, Grupo y Session estan mal referenciadas porque intenta utilizar las del sistema.
Devolver los códigos de estado HTTP correspondientes (200, 201, 204, 400, 404). No evidencia (deja todo automático a Django)
Nota:

Falta en requirements modulo django-cors-headers.
Las tablas Session, Usuarios y Rol, está utilizando las de Django que son django_session, auth_user, auth_group (no rol)

Programación Web II:

Estructura de carpetas modular. Logrado.
Componentes (HOME, DASHBOARD, QUIENES SOMOS). En Proceso. Solo entregan componentes básicos. Faltan componentes relacionados a las vistas propias de la apliación. 
Sistema de Ruteo. Permite Navegación. Incluye Ruta por defecto. Logrado. Todos deben entender el sistema de rutas SSR
Data Binding y Control de Flujo. Logrado. 
Formularios reactivos con validaciones básicas. No evidencia.
Buenas Prácticas: HTML y CSS. Logrado.
Observaciones. 1- Existen componentes con la propiedad standole en true. Esto no es requerido en la versión 21 de Angular. 

Cuidado con el uso de la IA o copiado y pegado... Muchas veces la IA genera código obsoleto o no recomendado para la versión 21 de Angular. 

Desarrollo de Software:

Documentacion Proyecto: Logrado. Agregaría más información en la descripción de las dailies. 
Ajustar y refinar los RF y RNF: Logrado.
HU refinadas con CA en ISSUES y page WIKI: Logrado, pero olvodaron agregar las HU a las ISSUES.
Wiki con secciones Home, Ceremonias, Actas, Documentacion: En las ceremonias scrum están incompletas y las actas deberían tener un apartado específico en donde se detallen las actividades de cada daily. En documentación falta enlace a documento de acuerdo a guía modelo.
Mejoras en Readme: Logrado.
GIT Workflow (main, release, develop)  Faltan release y develop.


***


## SPRINT 2
### PLANNING
**Fecha 24/5/26**
* Revisión del feedback del Sprint 1.
* Corrección del DER y modelo relacional (cardinalidades, relaciones directas, tabla intermedia muchos a muchos).
* Planear la implementación de los modelos faltantes en Django (Usuario personalizado, relación con Producto, corrección de tablas de sesión y grupos).
* Revisar endpoints CRUD completos para Usuario, Producto, Marca, Rubro y sus usos.
* Revisar donde se implementarian los códigos de estado HTTP explícitos (200, 201, 204, 400, 404) en las vistas de Django.
* Manejo de variables de entorno con .env considerando el entorno de cada compañero.
* Chequear SS y formularios reactivos con validaciones.
* Refinar las HU en Issues de GitHub para estre Sprint.
* Revisar ramas existentes en github.

### REUNIONES DE EQUIPO
26/05 – Reunión documentacion (Ana, Claudia)
Temas: actualizar la documentacion existente, agregar enlace a documento según guía modelo.

28/05 – Reunión frontend (Gabriel, Franco)
Temas:  corregir formularios reactivos para carga de productos, estructura de componentes faltantes.

30/05 – Reunión backend (Jesica, Sofía)
Temas: corrección del DER para realizar implementación de tablas intermedias.

01/06 – Reunión general
Participantes: todos
Temas: demostracion de lo que ha hecho cada equipo para ponernos al corriente de la situacion para luego no cometer errores a la hora de hacer pull request/merge

04/06 – Reunión pre-entrega
Participantes: todos
Temas: revisión final de código, revision de errores, pull request mal hechos (se volvieron a traer cambios viejos), mostrar el proyecto funcionando, mostrar documentacion y realizar correciones, mostrar peticiones y respuestas en postman, aclarar puntos faltantes en el proyecto, conversamos sobre la presentacion del proyecto y la defensa. Conversamos posibles puntos a mejorar si tenemos tiempo antes de la defensa.

### SPRINT RETROSPECTIVE
1. ¿Qué funcionó bien?
La organización por subequipos (backend, frontend, documentación) permitió abordar en paralelo las múltiples correcciones requeridas. 

2. ¿Qué no funcionó tan bien?
La integración entre backend y frontend llevó más tiempo de lo previsto porque algunos cambios en los modelos requirieron ajustes en los servicios de Angular. Hubo que hacer varias correciones en la base de datos. Se produjeron muchas migraciones causando problemas en el codigo. 

3. Aprendizaje:
Es fundamental validar el diseño de la base de datos (cardinalidades, claves, tablas intermedias) con el cliente o profesor antes de codificar los modelos.

### SPRINT REVIEW
Durante este sprint se realizaron los siguientes incrementos:

Backend:
* DER corregido con cardinalidades, relaciones directas entidad-entidad y tabla intermedia para muchos a muchos.
* Modelo Relacional actualizado.
* Modelos de Django: Usuario de django con email personalizado para iniciar sesion (en vez de username)
* Endpoints CRUD completos para Usuario, Producto, Marca, Rubro con códigos HTTP explícitos.
* Configuración de CORS y variables de entorno.

Frontend:
* Deshabilitado Server Side Rendering (SSR).
* Formularios reactivos con validaciones (alta y edición de productos).
* Componentes nuevos: menu. Muestra los productos y se puede modificar, eliminar, agregar nuevos productos una vez logueado.
* Data binding y control de flujo correctamente implementados.
* Eliminados componentes con standalone: true (no necesario en Angular 21).

### FEEDBACK
Pendiente...


## PERIODO DE AJUSTES FINALES (Post-Sprint 2)

FECHA: 06/06/2026 - 17/06/2026

Luego de la finalizacion del Sprint 2, el equipo dedicó un período a:
- Corregir las observaciones de los profesores.
- Implementar mejoras pendientes.
- Limpieza de código.
- Preparar el proyecto para la presentación final.

### REUNIONES DE EQUIPO
Debido a que algunos compañeros no logran levantar el proyecto por migraciones viejas, base de dato viejas y merges/pulls con conflictos decidimos continuar el desarrollo del proyecto en las 2 computadoras que funciona bien para no perder tiempo.   
Todas las funcionalidades que se realizaron a partir de ahora en el proyecto fueron llevadas a cabo mediante reuniones meet. En cada reunion participan todos los miembros del equipo y realizamos el codigo de forma conjunta.   
Una vez terminada la reunion, Jesica y Franco se encargan de probar las funcionalidades y cambios para ver si no hay errores.

- **06/06**: Revisión general de las funcionalidades del proyecto. Empezar con la vista de roles Administrador y Empleado.
- **11/06**: Corrección de CSS global y limpieza de estilos duplicados. Eliminar archivos residuales de SSR y spec.ts (no lo usamos para testing unitario por el momento). Empezamos con la funcionalidad "Gestionar equipo" para Administrador. Modificamos Guards para proteger rutas. 
- **13/06**: Funcionalidad "Cargar Excel" donde se cargan los datos de los productos de forma masiva a nuestra base de datos. Agregar Filtro de Rubro y Marca segun excel de cliente.
- **16/06**: Creación de componente "Volver" y página 404 personalizada. Comentar codigo de la funcionalidad "Ventas" ya que no llegamos a implementarla y no queremos mostrar codigo hardcodeado. "Ventas" queda pendiente de realizacion.
- **17/06**: Merge a develop. Revisar Wiki. Preparación para la defensa oral. 

### INCREMENTOS REALIZADOS
**Backend:**
- Vista `cargar_excel` para carga masiva de productos desde Excel.
- Función `estandarizar` unificada para el texto en formulario de productos (mayúsculas, sin tildes).
- Eliminación de modelos viejos (Usuario, Rol, Sesion) y `mi_proyecto/`.
- Eliminación de archivos innecesarios (tests.py vacíos, SSR, server.ts, spec.ts).
- Serializador `ProductoSerializer` mejorado: evita duplicados con `update_or_create` con la carga de productos.

**Frontend:**
- Componente reutilizable `Volver` para las distintas vistas de nuestro menu.
- Página 404 personalizada.
- Filtros de búsqueda por rubro y marca en el catálogo (con sugerencias automáticas).
- Carga de Excel integrada en el catálogo.
- Home diferenciado por roles: Administrador ve "Gestionar Equipo" (Crud usuarios), Empleado no.
- CSS global unificado en `styles.css` (sin clases duplicadas).

**Documentación:**
- README actualizado con todas las funcionalidades.
- Wiki completada con correcciones post-Sprint 2.
- Diagramas actualizados (DER, MER, Diagrama de Clases).
