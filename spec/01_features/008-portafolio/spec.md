# Spec: Despliegue en Producción y Presentación - OrusStyle

## Descripción
Este módulo final gestiona la transición del código desde la máquina local (Arch Linux) hacia la nube (AWS EC2). Garantiza que el proyecto OrusStyle conviva armónicamente con el portafolio personal del desarrollador (`mvargasdev.online`). Además, consolida la documentación pública del repositorio para servir como carta de presentación ante clientes o reclutadores.

## Requerimientos Funcionales (Infraestructura y Docs)
**Despliegue Técnico:**
- **Contenedores:** FastAPI se ejecutará dentro de un contenedor Docker. La base de datos SQLite debe residir en un `bind mount` o *Docker Volume* para asegurar que los datos no sean efímeros.
- **Proxy Inverso:** Nginx gestionará el tráfico entrante, sirviendo los estáticos de React y redirigiendo las peticiones `/api` al puerto interno del contenedor Docker.
- **Entorno (Env):** Carga estricta de las variables `.env` de producción (incluyendo URL de n8n, claves seguras para JWT, y CORS apuntando al dominio real, no a localhost).

**El Escaparate (`README.md`):**
- **Encabezado:** Nombre del proyecto, descripción sarcásticamente buena (modo economía de guerra) y *badges* de las tecnologías usadas (FastAPI, React, SQLite, n8n, AWS).
- **Arquitectura:** Diagrama Mermaid en formato código insertado en el Markdown mostrando el flujo completo de una compra.
- **Instrucciones de Clonado:** Pasos exactos para levantar el proyecto en local (`git clone`, `python -m venv`, `pip install`, `alembic upgrade head`).

## Criterios de Aceptación (Verificación)
- La aplicación responde perfectamente a través de Internet usando el dominio/subdominio acordado bajo HTTPS.
- El portafolio original del desarrollador en `mvargasdev.online` sigue intacto y 100% operativo (cero daños colaterales).
- Al reiniciar la máquina virtual de AWS, los datos del catálogo y pedidos de OrusStyle persisten (validación del volumen de Docker).
- El repositorio en GitHub luce profesional, documentado y visualmente atractivo.