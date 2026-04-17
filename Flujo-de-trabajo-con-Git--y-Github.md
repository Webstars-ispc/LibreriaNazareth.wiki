# Estructura de Branches 
```
main (código que funciona y está probado: solo se sube 1 vez antes de finalizar el Sprint)
  │
  └── develop (dónde integramos todos los cambios que cada desarrollador hace)
       │
       ├── Jesica-Aramayo          # Jesica trabaja en Inicio de sesion
       ├── Franco-Trivini          # Franco trabaja en Filtros
       └── Claudia-Farias          # Claudia trabaja en Productos
       └── Anabella-Medrano        # Anabella trabaja en Registro
       └── Sofia-Ledesma           # Sofia trabaja en Api
       └── Gabriel-Molina          # Gabriel trabaja en Pagina admin
```

# Flujo de trabajo Diario 
**Antes de empezar a escribir codigo**  
```
git checkout develop
git pull origin develop
git checkout mi-rama 
```
   
**Durante la realizacion de una issue/task**   
``` 
git add .
git commit -m "descripción clara de lo que hice"
git push origin mi-rama
```

**Al finalizar issue/task**
1. Crear Pull Request (feature/mi-rama → develop)
2. Un compañero revisa el código
3. Hacer merge
4. Asociar el pull request con tu issue/task
5. Cambiar el estado de la issue/task en el tablero Kanban

# 3. Convenciones para mensajes de commit
| Tipo | Cuando usarlo | commit |
| --- | --- | --- |
| `feat` | Nueva funcionalidad | `feat: componente de busqueda` |
| `fix` | Corregir un error | `fix: error al conectar Node con MySQL` |
| `style` | Cambios de formato (espacios, indentación) | `style: ordenar imports` |
| `refactor` | Mejorar código sin cambiar funcionalidad | `refactor: simplificar función de búsqueda` |
| `chore` | Tareas de construcción, herramientas o librerías | `chore: instalacion Angular` |
| `update` | Actualizar algo | `update: dependencias` |
| `delete` | Borrar algo | `delete: imports no usados` |
| `docs` | Actualizar documentación | `docs: agregar diagrama de base de datos` |
| `revert` | Deshacer un commit anterior | `revert: volver login anterior` |