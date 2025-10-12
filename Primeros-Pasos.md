# 🚀 Primeros Pasos

## Requisitos del Servidor

Para ejecutar KevFrame, tu entorno necesita cumplir con los siguientes requisitos:

* PHP 8.0+
* MySQL 5.7+
* Composer 2.0+

## Instalación

1.  **Clona el repositorio:**
    ```bash
    git clone [https://github.com/KEVAO18/KevFrame.git](https://github.com/KEVAO18/KevFrame.git)
    cd KevFrame
    ```

2.  **Instala las dependencias:**
    Usa Composer para instalar todas las dependencias del framework.
    ```bash
    composer install
    ```

## Configuración

1.  **Crea tu archivo de entorno:**
    Copia el archivo de ejemplo `.env.example` a un nuevo archivo llamado `.env`. Este archivo será ignorado por Git y contendrá tus variables de entorno locales.
    ```bash
    cp .env.example .env
    ```

2.  **Configura la base de datos:**
    Abre el archivo `.env` y ajusta las variables de la base de datos para que coincidan con tu configuración local.
    ```ini
    DB_HOST=localhost
    DB_NAME=kevframe
    DB_USER=root
    DB_PASS=
    ```

## Iniciar el Servidor de Desarrollo

KevFrame viene con un servidor de desarrollo integrado a través de su CLI.
```bash
php kev serve
```
¡Tu aplicación estará disponible en `http://localhost:8000`!