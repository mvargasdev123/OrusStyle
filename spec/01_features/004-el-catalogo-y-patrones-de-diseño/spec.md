# Spec: Catálogo y Patrones - OrusStyle

## Descripción
Este módulo expone el inventario de la tienda. Los clientes (y visitantes anónimos) pueden navegar por los productos de forma paginada y ver detalles. Los administradores tienen acceso exclusivo a los endpoints de mutación (crear, editar, eliminar) para gestionar el inventario. La arquitectura interna delega la creación al Patrón Factory y la persistencia al Patrón Repository.

## Requerimientos Funcionales (Endpoints)
**Públicos (Solo Lectura):**
- **`GET /api/v1/catalogo`**: Lista los productos activos. OBLIGATORIO implementar paginación (parámetros `limit` y `offset`). Un atacante no debe poder pedir 100,000 registros de un tirón para tumbar el servidor.
- **`GET /api/v1/catalogo/{id}`**: Devuelve la información detallada de un producto específico.

**Protegidos (Solo Admin):**
- **`POST /api/v1/catalogo`**: Recibe un JSON. Pasa por el `ProductoFactory` para estructurar los atributos variables, y se guarda vía `ProductoRepository`. 
- **`PUT /api/v1/catalogo/{id}`**: Actualiza campos (ej. cambiar precio o desactivar stock).
- **`DELETE /api/v1/catalogo/{id}`**: Borrado lógico (cambiar estado a inactivo) o físico (eliminar de la BD), protegido tras estricta validación de rol.

## Criterios de Aceptación (Verificación)
- El archivo `routers/catalogo.py` tiene estrictamente prohibido importar `Session` de SQLAlchemy directamente o hacer `.query()`. Todo pasa por `producto_repo.py`.
- Si se envía un tipo de producto no reconocido al Factory, este debe lanzar un error HTTP 400 controlado, no una excepción 500 no capturada.
- Las rutas de creación, edición y eliminación rechazan a usuarios comunes con un error HTTP 403 (Forbidden).