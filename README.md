# fullstack_developer_capstone

Este proyecto es una aplicación web full-stack responsiva para un concesionario de automóviles (Cars Dealership).
Permite a los usuarios ver las sucursales del concesionario, iniciar sesión y enviar reseñas.

## Tecnologías
- Frontend: React, Bootstrap
- Backend: Django, Node.js, Flask (Análisis de sentimientos)
- Base de datos: SQLite (Django), MongoDB (Reseñas)
- CI/CD: GitHub Actions
- Despliegue: Docker, IBM Cloud Code Engine

## Endpoints
- `GET /djangoapp/get_dealers`: Obtiene todos los concesionarios.
- `GET /djangoapp/get_dealers/<state>`: Obtiene concesionarios por estado.
- `POST /djangoapp/login`: Inicia sesión.