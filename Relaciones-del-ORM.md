# 🔗 Relaciones del ORM

El ORM de KevFrame te permite definir y trabajar con relaciones entre tus modelos de una forma intuitiva.

## Tipos de Relaciones

### Uno a Uno (`HasOne`)

Imagina un `User` que tiene un `Profile`.

```php
// En UserModel.php
public function profile() {
    return $this->hasOne(ProfileModel::class, 'user_id');
}

// Uso:
$user = UserModel::find(1);
$profile = $user->profile; // Carga el perfil relacionado
```

### Uno a Muchos (`HasMany`)

Un `User` tiene muchos `Posts`.

```php
// En UserModel.php
public function posts() {
    return $this->hasMany(PostModel::class, 'user_id');
}

// Uso:
$user = UserModel::find(1);
$posts = $user->posts; // Devuelve una colección de objetos PostModel
```

### Inversa (BelongsTo)

Un `Post` pertenece a un `User`.

```php
// En PostModel.php
public function user() {
    return $this->belongsTo(UserModel::class, 'user_id');
}

// Uso:
$post = PostModel::find(1);
$user = $post->user; // Carga el usuario propietario
```

### Muchos a Muchos (`BelongsToMany`)

Un `Post` puede tener muchas `Tags`, y una `Tag` pertenece a muchos `Posts`. Requiere una tabla pivote (ej. `post_tag`).

```php
// En PostModel.php
public function tags() {
    return $this->belongsToMany(TagModel::class, 'post_tag', 'post_id', 'tag_id');
}

// En TagModel.php
public function posts() {
    return $this->belongsToMany(PostModel::class, 'post_tag', 'tag_id', 'post_id');
}

// Uso:
$post = PostModel::find(1);
$tags = $post->tags; // Devuelve una colección de etiquetas
```