# Tareas: Portafolio, Despliegue y README

- [ ] 1. Crear el `Dockerfile` para el backend (Python 3.10 slim, copiando requerimientos, exponiendo el puerto 8000 e iniciando Uvicorn).
- [ ] 2. Crear un `docker-compose.yml` que defina el servicio backend y mapee un volumen local hacia la carpeta donde reside la base de datos `orusstyle.db`.
- [ ] 3. Ejecutar `npm run build` en el frontend para generar la carpeta `dist/` estática.
- [ ] 4. Escribir el bloque de configuración para Nginx (`location` para el frontend y `location /api` como `proxy_pass` hacia el contenedor).
- [ ] 5. Conectarse por SSH a la instancia de AWS EC2 y transferir los archivos (repositorio, build de React y `.env` de producción).
- [ ] 6. Levantar los contenedores en producción con `docker-compose up -d`.
- [ ] 7. Probar una venta completa en producción (desde el dominio público) verificando que el webhook de n8n se dispare correctamente.
- [ ] 8. Redactar el archivo `README.md` en la raíz del repositorio, incluyendo un diagrama Mermaid (arquitectura MVC y asincronismo con n8n) y *shields/badges*.
- [ ] 9. Subir los últimos *commits* del `README.md` y dejar el repositorio impecable.
- [ ] 10. Abrirse una cerveza (o bebida a elección). El MVP está vivo y en producción.