# Plan: Despliegue, Nginx y Escaparate (Portafolio Personal)

## Enfoque técnico
El objetivo es llevar OrusStyle a producción dentro de la infraestructura existente en `mvargasdev.online` (AWS EC2) mediante una operación quirúrgica que garantice cero tiempo de inactividad para el portafolio actual del desarrollador. Utilizaremos Docker para contenerizar el backend (FastAPI) y evitar conflictos de dependencias globales. El frontend (React) se compilará en archivos estáticos. Se configurará el proxy inverso (Nginx) del servidor para enrutar una ruta o subdominio específico hacia OrusStyle sin pisar las rutas del portafolio.
En paralelo, se redactará un `README.md` maestro en el repositorio, diseñado como una pieza de marketing técnico, con diagramas y descripciones que griten "Senior Backend Developer".

## Archivos a modificar y crear
- `Dockerfile` y `docker-compose.yml` (Nuevo: Empaquetado del backend)
- `nginx/orusstyle.conf` (Nuevo: Configuración del proxy inverso a inyectar en el servidor)
- `README.md` (Modificar: El escaparate visual del repositorio)
- `docs/architecture.md` (Nuevo: Opcional, para incluir diagramas Mermaid más pesados)

## Secuencia de acción
1. Analizar la configuración actual de Nginx en `mvargasdev.online` para determinar la mejor estrategia de enrutamiento (ej. `mvargasdev.online/orus` o `api.orus.mvargasdev.online`).
2. Contenerizar la aplicación (FastAPI + SQLite) asegurando que el archivo `.db` persista en un volumen externo de Docker para no borrar la base de datos cada vez que se reinicie el contenedor.
3. Compilar el frontend (React/Vite) para producción.
4. Ajustar la configuración del servidor AWS para servir OrusStyle.
5. Diseñar el `README.md` con *badges* tecnológicos, capturas de la UI, y un diagrama Mermaid explicando el flujo del Checkout y n8n.