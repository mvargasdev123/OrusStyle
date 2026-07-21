# Plan: Frontend React, Estado Global y Experiencia de Usuario

## Enfoque técnico
El frontend será una Single Page Application (SPA) ultraligera construida con React y empaquetada con Vite (porque la vida es muy corta para esperar a que Webpack compile). La arquitectura se basará en la separación estricta de responsabilidades: los componentes de la interfaz de usuario (UI) serán "tontos" (presentacionales), y toda la lógica pesada, peticiones a la API y manejo del carrito vivirá encapsulada en Custom Hooks y en el estado global gestionado por `zustand`. Es OBLIGATORIO configurar el cliente HTTP para que envíe las cookies de sesión en cada petición, de lo contrario la muralla de seguridad del backend nos bloqueará.

## Archivos a modificar y crear
- `frontend/package.json` (Nuevo: Dependencias del proyecto)
- `frontend/src/store/store_carrito.js` (Nuevo: Cerebro del carrito con persistencia)
- `frontend/src/store/store_usuario.js` (Nuevo: Cerebro de la sesión del usuario)
- `frontend/src/api/axios_client.js` (Nuevo: Instancia de Axios configurada)
- `frontend/src/hooks/useCarrito.js` (Nuevo: Puente entre el store y los componentes)
- `frontend/src/App.jsx` (Modificar: Enrutador principal)

## Secuencia de acción
1. Inicializar el proyecto con Vite (React + JavaScript/SWC).
2. Instalar y configurar Tailwind CSS para los estilos.
3. Configurar la instancia de Axios obligando a que `withCredentials = true` para que las cookies del backend fluyan libremente.
4. Crear los *stores* de Zustand atomizados (uno para el carrito persistido en LocalStorage, otro para la sesión).
5. Configurar el enrutador (`react-router-dom`) con rutas públicas (Catálogo, Checkout) y protegidas (Panel Admin).
6. Construir las vistas consumiendo los Custom Hooks.