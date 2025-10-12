# 💾 Migraciones y Seeders

## Migraciones

Las migraciones son como un sistema de control de versiones para tu base de datos. Te permiten definir y modificar las tablas de tu aplicación de forma programática.

### Crear una Migración

Usa el comando `make:migration` del CLI. Es recomendable que el nombre de la migración sea descriptivo de la acción que realiza.
```bash
# Ejemplo: Crear la tabla de usuarios
php kev make:migration create_users_table --table=users
```
Esto creará un nuevo archivo en el directorio `database/migrations/`.

### Estructura de una Migración

Cada migración tiene dos métodos: `up()` y `down()`.
* **`up()`**: Se ejecuta para aplicar los cambios a la base de datos (crear tablas, añadir columnas, etc.).
* **`down()`**: Se ejecuta para revertir los cambios del método `up()`.

Para definir la estructura de la tabla, se utiliza el `Schema Builder` y la clase `Blueprint`.

```php
// database/migrations/xxxx_create_users_table.php
public function up(): void
{
    Schema::create('users', function (Blueprint $table) {
        $table->idAutoIncrement(); // id INT AUTO_INCREMENT PRIMARY KEY
        $table->string('name', 100);
        $table->string('email')->unique();
        $table->string('password');
        $table->timestamps(); // created_at y updated_at
    });
}

public function down(): void
{
    Schema::dropIfExists('users');
}
```

### Ejecutar Migraciones

Para ejecutar todas las migraciones pendientes, usa el comando `migrate`:
```bash
php kev db:migrate
```

## Seeders y Factories

Los **Seeders** se usan para poblar tu base de datos con datos iniciales o de prueba. Las **Factories** te ayudan a generar grandes cantidades de datos falsos de manera conveniente.

### 1. Crear una Factory

Primero, crea una factory para un modelo específico.
```bash
php kev make:factory UserFactory
```
Luego, en `database/factories/UserFactory.php`, define la estructura de los datos falsos. KevFrame incluye la librería `FakerPHP` para esto.

```php
// UserFactory.php
use App\Models\UserModel;

protected string $model = UserModel::class;

public function definition(): array {
    return [
        'name' => $this->faker->name(),
        'email' => $this->faker->unique()->safeEmail(),
        'password' => password_hash('password', PASSWORD_DEFAULT),
    ];
}
```

### 2. Crear un Seeder

A continuación, crea un seeder que utilizará la factory.
```bash
php kev make:seeder UserSeeder
```
En `database/seeders/UserSeeder.php`, llama a tu factory para crear los registros.

```php
// UserSeeder.php
use App\Database\Factories\UserFactory;

public function run(): void
{
    // Crear 20 usuarios
    (new UserFactory())->count(20)->create();
    echo " - 20 usuarios creados.\n";
}
```

### 3. Ejecutar los Seeders

Finalmente, registra tu `UserSeeder` en `database/seeders/Seeder.php` y ejecuta el comando `db:seed`:

```php
// database/seeders/Seeder.php
public function run(): void
{
    $this->call([
        UserSeeder::class,
        // OtrosSeeders::class,
    ]);
}
```
Y en la terminal:
```bash
php kev db:seed
```