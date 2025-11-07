# 🚀 Primeros Pasos

## Requisitos del Servidor

Para ejecutar KevFrame, tu entorno necesita cumplir con los siguientes requisitos:

* PHP 8.0+
* MySQL 5.7+
* Composer 2.0+

## Instalación

**Inicia un proyecto:**
```bash
 composer create-project kevao-frame/kevframe
```

## Configuración

**Configura la base de datos:**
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
  npm run dev
  php kev serve
```
¡Tu aplicación estará disponible en `http://localhost:8000`!