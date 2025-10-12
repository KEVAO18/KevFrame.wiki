# 🛠️ Comandos CLI

El CLI de KevFrame (`php kev`) es tu principal herramienta de desarrollo.

### Comandos Disponibles

* `php kev serve`: Inicia el servidor de desarrollo.
* `php kev help`: Muestra la ayuda.
* `php kev version`: Muestra la versión del framework.

### Generadores de Código (`make`)

* `php kev make:controller NombreController`: Crea un nuevo controlador.
* `php kev make:handler NombreHandler`: Crea una nuevo Handler.
* `php kev make:interface NombreInterface`: Crea una nueva interfaz.
* `php kev make:component NombreComponent`: Crea un nuevo componente de vista.
* `php kev make:view nombre-vista`: Crea un nuevo archivo de vista.
* `php kev make:model NombreModelo`: Crea un nuevo modelo, introspeccionando la tabla de la base de datos si existe.
* `php kev make:migration nombre_migracion --table=nombre_tabla`: Crea un nuevo archivo de migración.
* `php kev make:factory NombreFactory`: Crea una nueva factory para los seeders.
* `php kev make:seeder NombreSeeder`: Crea un nuevo seeder.

### Comandos de Base de Datos (`db`)

* `php kev db:create`: Crea la base de datos si no existe.
* `php kev db:migrate`: Ejecuta las migraciones pendientes.
* `php kev db:seed`: Puebla la base de datos con los seeders.