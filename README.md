# Backend - BOCAR

API REST construida con Django y MySQL.

## Requisitos

- Python 3.10+
- MySQL 8.0+
- pip

## Instalación

```bash
# 1. Clonar el repositorio y entrar al backend
cd backend

# 2. Crear y activar el entorno virtual
python -m venv venv
venv\Scripts\Activate.ps1

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales de MySQL

# 5. Aplicar migraciones
python manage.py migrate

# 6. Crear superusuario (opcional)
python manage.py createsuperuser

# 7. Correr el servidor
python manage.py runserver
```

## Variables de entorno (`.env`)

```
SECRET_KEY=tu_secret_key
DEBUG=True
DB_NAME=bocar_db
DB_USER=root
DB_PASSWORD=tu_password
DB_HOST=localhost
DB_PORT=3306
```

## Estructura del proyecto

```
backend/
├── venv/
├── apps/
│   └── (aquí van las apps de Django)
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── .env
├── .env.example
├── .gitignore
├── manage.py
└── requirements.txt
```

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/` | Healthcheck |
| GET | `/admin/` | Panel de administración |

## Comandos útiles

```bash
# Crear nueva app
python manage.py startapp nombre_app

# Generar migraciones
python manage.py makemigrations

# Aplicar migraciones
python manage.py migrate
```