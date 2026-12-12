# SmartBooking (backend)

API REST de SmartBooking, hecha con Django REST Framework. Es el backend de la
app Android [smartbooking-app](https://github.com/smartbooking-solutions-scarlata/smartbooking-app).
Final Libre, Módulo: Programador de Aplicaciones Móviles.

## Funcionalidades

- Registro, login, refresh y logout con JWT (los tokens de logout se bloquean).
- Perfil propio.
- Reservas con CRUD, con reglas de negocio (horarios válidos, sin fechas pasadas, sin superposición).
- Usuarios (solo administrador): listado y activar/desactivar.
- Roles `usuario` y `administrador`, con permisos por rol.
- Registro de eventos de seguridad en el logger `security`.

## Requisitos

- Python 3.14.2
- MySQL (probado con servidor 9.5.0)
- Dependencias en `requirements.txt` (Django 6.0.x, djangorestframework,
  djangorestframework-simplejwt, django-cors-headers, mysqlclient, python-dotenv)

## Instalación

```
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Configuración

Copiar `.env.example` a `.env` y completar los valores propios:

```
SECRET_KEY=...        (clave larga y aleatoria)
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1,10.0.2.2
DB_NAME=smartbooking
DB_USER=...
DB_PASSWORD=...
DB_HOST=localhost
DB_PORT=3306
```

El archivo `.env` no se versiona. Para probar desde un celular físico, agregar
la IP de la PC en la red wifi a `ALLOWED_HOSTS`.

## Base de datos

1. Crear una base vacía llamada `smartbooking` en MySQL (charset utf8mb4).
2. Aplicar las migraciones: `python manage.py migrate`

## Ejecución

```
python manage.py runserver 0.0.0.0:8000
```

## Usuarios de prueba

Hay un usuario común y un administrador para pruebas. Las credenciales se
entregan por separado y no se publican acá. Un usuario se registra siempre con
rol `usuario`; solo un administrador puede cambiar roles.
El rol `administrador` no se puede asignar por la API al registrarse. La cuenta de
administrador inicial se asignó desde el shell de Django (`python manage.py shell`),
y luego otros administradores pueden cambiar roles con el PATCH.

## Endpoints principales

| Método | Ruta | Acceso |
|---|---|---|
| POST | /api/auth/register/ | público |
| POST | /api/auth/login/ | público |
| POST | /api/auth/refresh/ | público (con refresh token) |
| POST | /api/auth/logout/ | autenticado |
| GET/PUT | /api/perfil/ | autenticado |
| GET/POST | /api/reservas/ | autenticado |
| GET/PUT/PATCH/DELETE | /api/reservas/{id}/ | dueño o administrador |
| GET | /api/usuarios/ | administrador |
| GET/PATCH | /api/usuarios/{id}/ | administrador |

## Seguridad

- Contraseñas hasheadas; el rol no se puede enviar en el registro.
- El token de un usuario desactivado se rechaza en cada request.
- Un administrador no puede cambiar su propio rol ni desactivarse (400).
- Límite de intentos en login y registro (throttling).
- Los accesos denegados (403) y los logins fallidos se registran en `security`.