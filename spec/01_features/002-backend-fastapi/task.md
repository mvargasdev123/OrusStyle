# Tareas: API Backend Core (FastAPI)

- [ ] 1. Instalar `fastapi`, `uvicorn`, `pydantic-settings` y actualizar `requirements.txt`.
- [ ] 2. Crear `backend/core/config.py` y configurar la clase base para leer variables de entorno (ej. `PROJECT_NAME`, `API_V1_STR`).
- [ ] 3. Crear `backend/api/dependencies.py` e implementar la función `get_db()` usando `yield` para manejar la sesión de SQLAlchemy.
- [ ] 4. Crear la estructura atómica para validaciones: `backend/schemas/__init__.py` y `backend/schemas/base.py`.
- [ ] 5. Crear `backend/routers/health.py` e implementar el endpoint `GET /health` que utilice la dependencia `get_db` para verificar la base de datos.
- [ ] 6. Crear `backend/main.py` e instanciar `FastAPI()` con títulos y descripciones del proyecto.
- [ ] 7. Configurar `CORSMiddleware` en `main.py` para permitir métodos, headers y credenciales desde el frontend local.
- [ ] 8. Incluir el router de `health.py` en `main.py` bajo el prefijo `/api/v1`.
- [ ] 9. Ejecutar el servidor y verificar manualmente en `/docs` que el endpoint responda correctamente.

