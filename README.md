# CYTalk

Aplicación de chat móvil en tiempo real con React Native y Expo. Django REST Framework gestiona las cuentas y Django Channels entrega los mensajes por WebSocket. Puedes crear salas, compartir imágenes y reaccionar a mensajes. El proyecto también integra notificaciones push con Firebase Cloud Messaging.

## Cómo se usa

Inicia sesión, elige una sala y abre la conversación. Las capturas muestran el flujo en la aplicación.

| Salas | Conversación | Imagen compartida |
| --- | --- | --- |
| ![Lista de salas](screenshots/rooms.jpeg) | ![Conversación en CYTalk](screenshots/chat.jpeg) | ![Imagen adjunta a un mensaje](screenshots/image.jpeg) |

## Puesta en marcha local

El backend usa Python 3.12 y PostgreSQL. Instala sus dependencias en un entorno virtual desde la raíz del repositorio. El `pyproject.toml` contiene la configuración de formato.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install Django djangorestframework djangorestframework-simplejwt channels daphne psycopg2-binary drf-yasg firebase-admin Pillow
```

Crea una base PostgreSQL de desarrollo y ajusta `DATABASES` en [settings.py](cytalk_backend/settings.py) a tus datos locales. Luego aplica las migraciones e inicia el servidor:

```bash
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

La API se puede explorar en `http://127.0.0.1:8000/swagger/` desde el equipo que ejecuta Django.

En otra terminal, instala las dependencias del cliente:

```bash
cd cytalk_frontend
npm ci
npx expo start
```

Configura las direcciones HTTP y WebSocket para que apunten al servidor de desarrollo. Desde un teléfono físico, usa la IP local del equipo que ejecuta Django y agrégala a `ALLOWED_HOSTS`. Las notificaciones push requieren la configuración de Firebase del backend y del cliente móvil. Las capturas permiten revisar el flujo sin esa configuración.

## Código

El backend se inicia desde [manage.py](manage.py). Las salas y mensajes están en [chat](chat/) y las pantallas de Expo en [cytalk_frontend/src](cytalk_frontend/src/).

**Christian Ytuza** · [Portafolio](https://ytuza.com/)
