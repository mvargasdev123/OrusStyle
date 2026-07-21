# Tareas: Frontend React y Zustand

- [ ] 1. Ejecutar `npm create vite@latest frontend -- --template react` para generar la base del proyecto.
- [ ] 2. Instalar dependencias clave: `npm install zustand react-router-dom axios`.
- [ ] 3. Instalar dependencias de UI: `npm install -D tailwindcss postcss autoprefixer` y ejecutar `npx tailwindcss init -p`.
- [ ] 4. Crear `frontend/src/api/axios_client.js` configurando una instancia de Axios con `baseURL` apuntando al backend y `withCredentials: true`.
- [ ] 5. Crear `frontend/src/store/store_carrito.js` usando `persist` de Zustand para guardar en LocalStorage.
- [ ] 6. Crear `frontend/src/store/store_usuario.js` para manejar el estado de autenticación.
- [ ] 7. Configurar `react-router-dom` en `frontend/src/App.jsx` con el Layout principal (que incluye el Navbar con el icono del carrito).
- [ ] 8. Crear la página `Catálogo` que haga GET a `/api/v1/catalogo` usando la instancia de Axios y muestre las tarjetas de productos.
- [ ] 9. Crear la página `Checkout` que lea el store del carrito y haga un POST a `/api/v1/checkout`.
- [ ] 10. Crear formulario de `Login` que consuma el endpoint y actualice el store de sesión al recibir un HTTP 200.