# 💾 El ORM de KevFrame

El ORM (Mapeo Objeto-Relacional) de KevFrame está diseñado para que interactúes con tu base de datos de una forma intuitiva y orientada a objetos, usando el patrón **Active Record**. Cada tabla de tu base de datos tiene un "Modelo" correspondiente que se utiliza para interactuar con esa tabla.

## Creando un Modelo

La forma más fácil de crear un modelo es a través del CLI:
```bash
php kev make:model NombreEnSingular
```
Por ejemplo, para una tabla `users`, crearías el modelo `User`:
```bash
php kev make:model User
```
KevFrame intentará inspeccionar la tabla `users` y autocompletar las propiedades del modelo. Si la tabla no existe, creará un modelo vacío.

## Operaciones CRUD

### Leer Datos

Para encontrar un registro por su clave primaria, usa el método `find()`:
```php
$user = UserModel::find(1);
echo $user->name;
```

### Crear Registros

Crea una nueva instancia del modelo, asigna los atributos y llama al método `save()`:
```php
$user = new UserModel();
$user->name = 'Juan Perez';
$user->email = 'juan@example.com';
$user->save();
```

### Actualizar Registros

Encuentra un modelo, cambia sus atributos y vuelve a llamar a `save()`:
```php
$user = UserModel::find(1);
$user->name = 'Juan Pérez Actualizado';
$user->save();
```

### Eliminar Registros

Encuentra un modelo y llama al método `delete()`:
```php
$user = UserModel::find(1);
$user