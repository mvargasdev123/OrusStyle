# Spec: Frontend React y Zustand - OrusStyle

## Descripción
Construcción de la interfaz gráfica que consumirá la API de FastAPI. Este módulo es la cara visible de OrusStyle. Debe ser extremadamente rápido, responsivo (adaptable a móviles porque ahí es donde la gente compra), y manejar el estado del usuario sin perder los productos del carrito si se recarga la pestaña por accidente.

## Requerimientos Funcionales (Vistas y Lógica)
**Rutas de UI (`react-router-dom`):**
- **`/` (Home/Catálogo):** Muestra el listado de productos consumiendo el endpoint paginado del backend.
- **`/checkout`:** Vista del carrito donde el usuario revisa sus productos y hace clic en "Comprar vía WhatsApp" (disparando el endpoint de FastAPI).
- **`/login`:** Formulario de acceso.
- **`/admin` (Ruta Protegida):** Panel exclusivo para que el administrador agregue, edite o elimine productos. Si el usuario no tiene rol admin, lo patea al Home.

**Estado Global (Zustand):**
- El **Carrito** DEBE guardarse automáticamente en el `LocalStorage`. Debe tener funciones para `agregar_producto(id, cantidad)`, `eliminar_producto(id)`, y `limpiar_carrito()`.
- La **Sesión** guardará la información básica del usuario logueado, alimentándose del endpoint `GET /api/v1/auth/me`. (Recuerda: el token JWT NO se guarda en Zustand ni LocalStorage, vive en la cookie).

## Criterios de Aceptación (Verificación)
- El cliente HTTP (Axios o Fetch) envía automáticamente el header de credenciales para que las cookies JWT funcionen con FastAPI.
- El carrito sobrevive a un `F5` (recarga de página).
- Los componentes visuales `.jsx` NO contienen lógica de cálculos de precios totales; eso lo hace un Custom Hook o se recibe desde el backend.
- La consola del navegador no lanza advertencias rojas ni errores de dependencias cíclicas.