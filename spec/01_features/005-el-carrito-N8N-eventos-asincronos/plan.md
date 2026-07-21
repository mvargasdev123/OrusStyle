# Plan: Motor de Checkout, Zero Trust y Eventos Asíncronos (n8n)

## Enfoque técnico
El objetivo es procesar las órdenes de compra con una arquitectura desacoplada y una paranoia absoluta. Aplicaremos el principio de **Zero Trust**: el frontend solo enviará una lista de IDs de productos y sus cantidades; el backend extraerá los precios reales de SQLite y hará la matemática. 
Para la comunicación con n8n, utilizaremos un enfoque basado en el **Patrón Observer** usando `BackgroundTasks` de FastAPI. Esto asegura que la petición HTTP del usuario finalice instantáneamente y la comunicación con el webhook de n8n se procese en segundo plano, evitando cuellos de botella.

## Archivos a modificar y crear
- `backend/schemas/pedido.py` (Nuevo: Esquemas de entrada del carrito)
- `backend/repositories/pedido_repo.py` (Nuevo: Lógica de base de datos para guardar el pedido)
- `backend/services/n8n_client.py` (Nuevo: Cliente HTTP asíncrono para disparar el webhook)
- `backend/routers/checkout.py` (Nuevo: Endpoint del motor de ventas)
- `backend/main.py` (Modificar: Registrar el router)

## Secuencia de acción
1. Definir los esquemas de Pydantic que recibirán únicamente `producto_id` y `cantidad`. Prohibido aceptar precios.
2. Construir la lógica de validación en `pedido_repo.py` que cruce los IDs recibidos con los precios actuales en la base de datos para calcular el gran total.
3. Crear el servicio `n8n_client.py` que utilizará `httpx` para enviar un POST al webhook de n8n.
4. Desarrollar el router `checkout.py` inyectando `BackgroundTasks`. Al procesar el pedido, se guarda en SQLite y se encola el aviso a n8n.
5. Inyectar URL del webhook en el entorno (`.env`).