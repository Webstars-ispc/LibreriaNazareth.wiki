#  1. Visión general del proyecto
El sistema de **XXXXXXXXXXXXX** es una plataforma web diseñada para facilitar a los usuarios.... 

***
## 1.1 ¿De que trata el proyecto?
Este proyecto es la continuación del sistema de biblioteca que desarrollamos el año pasado. En primer año construimos una versión funcional usando HTML, CSS, JavaScript, Python y MySQL. Este año vamos a migrar ese mismo sistema a un stack más profesional: Angular, TypeScript, Node.js, Django y MySQL.

## 1.2 ¿Por qué cambiamos de tecnologías?  
| Tecnologías 1ra etapa | Tecnologías 2da etapa | ¿Por qué el cambio? |  
| --- | --- | --- |  
| HTML/CSS/JS | Angular + TypeScript | Mejor organización del código y reutilizacion de componentes |  
| Python | Node.js + Django | Responsabilidades separadas: Node (busquedas rapidas), Django (base de datos, admin, api) |  
| Consultas Sql directas | MySQL + Django | Facilita trabajar con la base de datos | 

## 1.3 Stack tecnologico
### Primera Etapa (Frontend) 
* **HTML:** Estructura básica de la página web. 
* **CSS:** Estilos para la presentación y el diseño. 
* **JavaScript:** Funcionalidades interactivas para el usuario. 

### Segunda Etapa (Frontend y Backend) 
* **TypeScript:** Mejora la calidad del código y la productividad en el desarrollo. JavaScript con tipos.
* **Angular:** Framework para organizar el frontend en componentes reutilizables. 
* **Django:** Framework de desarrollo backend en Python para la lógica del negocio y la gestión de datos.  
* **NodeJs:** JavaScript que corre en el servidor.   
* **Base de Datos Relacional:** Utilización de una base de datos relacional MySQL para almacenar la información de los usuarios, xxx, xxx.

# 2. Arquitectura del sistema  
```
+----------------+
|   Navegador    |
|   (Usuario)    |
+-------+--------+
        |
        | (Angular hace peticiones)
        |
+-------v--------+
|   Angular      |  <- Frontend (lo que ve el usuario / interfaz)
|   (Puerto xxxx)|
+-------+--------+
        |
        | (HTTP - peticiones a dos servidores)
        |
+-------v--------+          +----------------+
|   Node.js      |          |    Django      |
|   (Puerto xxxx)|          |   (Puerto xxxx)|
+-------+--------+          +-------+--------+
peticiones rápidas          lógica compleja y seguridad
(busquedas)                 (pagos, actualizacion stock)
        |                           |
        | (ambos leen/escriben)     |
        |                           |
        +-----------v---------------+
                    |
            +-------v-------+
            |    MySQL      |  <- Guarda todos los datos 
            |  (Puerto xxxx)| 
            +---------------+
```

# 3. Configuración Entorno de Desarrollo

| Tecnología | Versión | ¿Cómo verifico que está instalado? |
| -- | -- | -- |
| Node.js | 24.14.1 | `node --version`  |
| Angular CLI | 21.2.7 | `ng version` |
| Python | x.xx | `python --version` |
| MySQL | x.x | `mysql --version` |
| Git | cualquier versión reciente | `git --version` |


# 4.  DOCUMENTO IEEE-830
En este apartado proporcionaremos los Requisitos del sistema xxxxx mediante el 
[Documento ieee-830](url)  
 

# 5. FrontEnd
Toda la informacion requerida sobre el FrontEnd de nuestra aplicación se encuentra en [README FRONTEND](url)  

# 6. BackEnd
Toda la informacion requerida sobre el BackEnd de nuestra aplicación se encuentra en [README BACKEND](url)  

# 7. Miembros del equipo:
| **Scrum Master** | Github |
| --- | --- |
| Anabella | [usuario de github](url) |

| **Developer Team** | Github |
| --- | --- |
| Franco | [FrancoTrivini](https://github.com/FrancoTrivini) |
| Sofia | [claudiafarias](https://github.com/claudiafarias2022) |
| Claudia | [usuario de github](url) |
| Jesica | [usuario de github](url) |
| Gabriel | [usuario de github](url) |



