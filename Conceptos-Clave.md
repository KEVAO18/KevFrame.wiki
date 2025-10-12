# 📚 Conceptos Clave

## Enrutamiento

Las rutas de tu aplicación se definen en `src/Core/routes.php`. KevFrame permite definir rutas para los principales métodos HTTP.

```php
// src/Core/routes.php
$router->get('/ruta', \App\Http\Controllers\MiController::class, 'metodo');
$router->post('/ruta', \App\Http\Controllers\MiController::class, 'otroMetodo');
```

También puedes definir parámetros en tus rutas:
```php
$router->get('/users/{id}', \App\Http\Controllers\UserController::class, 'show');
```

## Controladores

Los controladores se encargan de la lógica de tu aplicación y se encuentran en `src/http/controllers/`.

Un controlador básico tiene esta estructura:
```php
<?php
namespace App\Http\Controllers;

use App\Core\View;

class MiController {
    public function metodo() {
        $data = ['mensaje' => 'Hola desde el controlador'];
        View::render('vista/miVista', $data);
    }
}
```

## Vistas y Motor de Plantillas

KevFrame utiliza un motor de plantillas llamado **KevEngine**, inspirado en Blade de Laravel.

* **Mostrar variables:** `{{ $variable }}` (escapado por defecto para prevenir XSS).
* **Mostrar HTML crudo:** `@raw($variableHtml)`.
* **Estructuras de control:** `@if`, `@foreach`, `@switch`.
* **Layouts y Secciones:** Usa `@extends('layout')` y `@section('nombre') ... @endsection` para construir tus vistas.