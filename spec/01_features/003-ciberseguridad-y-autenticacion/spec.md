# Spec: Seguridad y Autenticación JWT - OrusStyle

## Descripción
Módulo encargado de gestionar la identidad de los usuarios y proteger los recursos del sistema. Implementa registro seguro, inicio de sesión mediante cookies `HttpOnly`, y provee las dependencias necesarias para que otras rutas del sistema puedan bloquear el acceso a usuarios no autorizados o verificar si el usuario es un cliente normal o un administrador.

## Requerimientos Funcionales (Endpoints)
**Rutas de Autenticación (`/api/v1/auth`):**
- **`POST /register`**: Recibe email y contraseña. Hashea la contraseña con `bcrypt` y guarda el usuario en SQLite con rol predeterminado de 'cliente'. Ignora cualquier intento de inyectar roles superiores.
- **`POST /login`**: Recibe email y contraseña. Verifica las credenciales. Si son válidas, genera un JWT y devuelve un `Response` configurando una cookie llamada `access_token` con los flags `HttpOnly=True`, `Secure=True` (en prod), y `SameSite='Lax'`.
- **`POST /logout`**: Elimina la cookie del navegador estableciendo su fecha de expiración en el pasado.
- **`GET /me`** (Protegido): Devuelve los datos básicos del usuario actualmente logueado. Sirve para que el frontend de React sepa quién está usando la app.

## Criterios de Aceptación (Verificación)
- Ninguna contraseña se guarda en texto plano en el archivo `.db`.
- El endpoint de Login NO devuelve el token en el cuerpo del JSON, únicamente en las cabeceras (`Set-Cookie`).
- Si un usuario no logueado intenta acceder a `/me`, el servidor responde con un flamante y contundente error `401 Unauthorized`.
- La clave secreta del JWT debe ser inyectada por variables de entorno y documentada en el `.env.example`.