# Librioo — Plataforma para escritores y lectores (Django 5)

Este proyecto implementa las funcionalidades solicitadas para **escritores** y **lectores** sobre tus plantillas estáticas.
Incluye gestión de libros y capítulos, comentarios, likes, encuestas, comunidad, clubs, notificaciones, seguimiento y ventas con Stripe.

## Instalación rápida

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py makemigrations accounts library community payments notifications
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Variables de entorno (opcional, para pagos y email)

- `STRIPE_SECRET_KEY` — clave secreta de Stripe
- `STRIPE_PRICE_BOOK_<BOOK_ID>` — (opcional) price id para cada libro de pago
- `EMAIL_HOST`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_PORT`, `EMAIL_USE_TLS`

## Publicación programada de capítulos
Hay un comando para publicar capítulos programados. Ejecútalo por cron cada 5 minutos:
```bash
python manage.py publish_scheduled_chapters
```

## Estructura de apps
- `apps/accounts` — Usuario, perfiles, social login (allauth)
- `apps/library` — Libros, capítulos, categorías, colaboraciones, comentarios, likes, encuestas, métricas
- `apps/community` — Muro, retos, clubs y membresías
- `apps/notifications` — Notificaciones y suscripciones (seguir libros/usuarios)
- `apps/payments` — Compra de libros vía Stripe
- `apps/common` — Reportes/moderación, utilidades

Los HTML/CSS/JS de tu plantilla están integrados en `apps/library/templates` y `apps/library/static`.

## Configuración segura obligatoria

Antes de ejecutar cualquier comando Django, configura `DJANGO_SECRET_KEY` con una clave nueva, única y guardada fuera de Git. La aplicación falla si falta esta variable. No reutilices claves publicadas previamente.

Configura `EMAIL_HOST_PASSWORD` mediante el entorno para el buzón SMTP. Si no está definida se mantiene vacía; no existe contraseña incluida en el código. Una credencial ya publicada debe revocarse en su proveedor aunque se retire del repositorio.

`.env.example` contiene únicamente nombres y campos vacíos. Este proyecto usa `os.environ`: copiar la plantilla no carga el archivo automáticamente; inyecta sus valores mediante tu terminal, servicio o gestor de secretos. Nunca publiques `.env`, entornos virtuales, bytecode, bases de datos, sesiones ni copias de seguridad.

Después de configurar el entorno, crea o migra tu propia base de datos con `python manage.py migrate`. La base de datos local no se distribuye con el código.
