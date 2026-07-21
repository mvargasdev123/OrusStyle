# ORUS STYLE - ROADMAP DE DESARROLLO (HOJA DE RUTA ESTRICTA)

## FASE 1: FUNDACIÓN, BASE DE DATOS Y ARQUITECTURA CORE
**Objetivo:** Levantar los cimientos del backend en FastAPI y dejar la base de datos lista.
1. **Configuración del Monorepo y Entornos:** Setup del `venv`, `.env.example`, y `.gitignore` estricto.
2. **Conexión a SQLite:** Configurar SQLAlchemy 2.0 asegurando compatibilidad con hilos y Foreign Keys activadas.
3. **Modelos Base (Tablas):** Crear los modelos de `Usuarios`, `Productos` (preparado para herencia polimórfica/Factory) y `Favoritos`.
4. **Migraciones:** Configurar Alembic y generar la migración `001_initial_schema`.

## FASE 2: CIBERSEGURIDAD Y AUTENTICACIÓN (EL MURO DE FUEGO)
**Objetivo:** Nadie entra sin permiso y las credenciales viajan blindadas.
1. **Registro y Hashing:** Endpoint de creación de usuarios con contraseñas hasheadas (bcrypt) y bloqueo de Mass Assignment vía Pydantic.
2. **Login y Cookies Seguras:** Endpoint de login que genere un JWT y lo inyecte obligatoriamente en una cookie `HttpOnly`.
3. **Middlewares y Dependencias:** Crear la función `Depends()` en FastAPI para extraer el usuario de la cookie y verificar roles (Admin vs Cliente).

## FASE 3: EL CATÁLOGO Y PATRONES DE DISEÑO
**Objetivo:** Darle vida a los productos aplicando abstracción y código limpio.
1. **Patrón Repository (Productos):** Implementar la clase que aislará las consultas de base de datos para el catálogo.
2. **Patrón Factory:** Implementar la lógica para crear anillos y otras joyas de forma dinámica.
3. **Endpoints del Catálogo:** Rutas CRUD (Create, Read, Update, Delete) para el administrador, y rutas de solo lectura para los clientes. Todo paginado obligatoriamente.

## FASE 4: EL CARRITO, N8N Y EVENTOS ASÍNCRONOS
**Objetivo:** El motor de ventas y la automatización sin fricción.
1. **Lógica de Checkout (Backend):** Endpoint protegido que recibe los IDs de los productos, recalcula el precio total consultando SQLite (Zero Trust) y guarda la orden.
2. **Patrón Observer (Eventos):** Implementar `BackgroundTasks` en FastAPI para que, al guardar la orden, se dispare el evento que envía el payload al Webhook de n8n.
3. **Panel de Admin (Opcional MVP):** Endpoints básicos para obtener métricas de ventas y favoritos de los usuarios.

## FASE 5: FRONTEND REACT Y EXPERIENCIA PREMIUM
**Objetivo:** Conectar la interfaz gráfica (basada estrictamente en el diseño de Figma) con el motor del backend.
1. **Arquitectura React:** Setup de Vite, enrutador y modularidad de componentes.
2. **Estado Global (Zustand):** Crear `store_carrito.js` (con persistencia en LocalStorage) y `store_usuario.js`.
3. **Integración API (Custom Hooks):** Crear los hooks para comunicarse con FastAPI, asegurando que las peticiones incluyan credenciales (para enviar las cookies).
4. **Vistas Principales:** Renderizar el Home (con posibles animaciones ligeras o modelos 3D del Figma), el Catálogo, el Login/Registro y el Checkout con redirección a WhatsApp.

## FASE 6: DESTRUCCIÓN Y QA (SALA DE TORTURAS)
**Objetivo:** Romper el código antes de que lo haga un cliente o un atacante.
1. **Pruebas Unitarias Backend:** Ejecutar Pytest con una base de datos en memoria para validar la inyección de dependencias y el manejo de errores.
2. **Auditoría IDOR:** Escribir pruebas específicas para intentar borrar un producto de favoritos usando el token de un usuario diferente.
3. **Simulación de Carga:** Probar la paginación solicitando volúmenes masivos de datos irreales.

## FASE 7: PRESENTACIÓN Y ESCAPARATE (EL README PERFECTO)
**Objetivo:** Vender el proyecto. El código no solo debe funcionar, debe lucir como la obra maestra de un desarrollador profesional listo para el mundo freelance.
1. **Diseño del README.md:** Crear un documento visualmente impactante en la raíz del monorepo. Debe incluir escudos (badges) tecnológicos, una descripción sarcásticamente buena del MVP, y capturas de pantalla de la interfaz que haga la diseñadora.
2. **Documentación Gráfica:** Generar diagramas de arquitectura (usando Mermaid.js o embebiendo imágenes) que expliquen visualmente cómo FastAPI, SQLite, React y n8n interactúan. 
3. **Preparación para Portafolio:** Asegurar que los assets visuales y la estructura del README estén optimizados y empaquetados para ser fácilmente vinculados o incrustados en un portafolio web personal. El repositorio debe gritar "contrátame, sé lo que hago".

