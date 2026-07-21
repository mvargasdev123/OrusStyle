# Spec: API Backend Core (FastAPI) - OrusStyle

## Descripción
Construcción del núcleo de la API RESTful utilizando FastAPI. Este módulo actúa como el orquestador principal del backend, encargado de recibir peticiones HTTP, aplicar políticas de seguridad básicas (CORS), inyectar la conexión a SQLite en las rutas que lo necesiten, y exponer un endpoint público para verificar la salud del servidor. Se documentará automáticamente usando Swagger UI.

## Requerimientos Funcionales (Endpoints Base)
**Públicos:**
- **`GET /api/v1/health`**: Un endpoint de "pulso" (Healthcheck). Debe retornar un JSON simple (ej. `{"status": "ok", "db": "conectada"}`) verificando que FastAPI está vivo y puede comunicarse con la base de datos sin colapsar.

**Arquitectura Interna:**
- **CORS Estricto:** Permitir orígenes específicos (el puerto de desarrollo de Vite, ej. `http://localhost:5173`) y rechazar peticiones de dominios no autorizados.
- **Inyección de DB:** Un generador `yield` que entregue una sesión de SQLAlchemy a la ruta que la pida y asegure el `.close()` automático al finalizar la petición, incluso si ocurre un error (uso de `finally`).
- **Esquemas Modulares:** La validación de entrada/salida utilizará Pydantic v2, con archivos separados por dominio (listos para ser rellenados en fases posteriores).

## Criterios de Aceptación (Verificación)
- Al ejecutar `uvicorn backend.main:app --reload`, el servidor levanta sin errores de importación circular.
- La documentación interactiva está disponible y es 100% funcional en `http://localhost:8000/docs`.
- El endpoint `/api/v1/health` responde con código `200 OK`.
- Se puede inyectar la dependencia `get_db` en el endpoint de health para validar que la conexión a SQLite está operativa.