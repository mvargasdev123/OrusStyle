# Plan: Ciberseguridad y Autenticación (El Muro de Fuego)

## Enfoque técnico
El objetivo de esta fase es implementar una barrera de seguridad impenetrable (Zero Trust). Los usuarios no son de fiar. Se implementará un sistema de autenticación sin estado (stateless) basado en JSON Web Tokens (JWT). Para evitar vulnerabilidades críticas como ataques XSS que roben credenciales desde el frontend (React), los tokens NUNCA se enviarán como texto plano en el cuerpo de la respuesta JSON, sino que se inyectarán directamente desde el backend en una cookie estricta de tipo `HttpOnly`. Las contraseñas serán trituradas y cifradas utilizando el algoritmo `bcrypt`.

## Archivos a modificar y crear
- `backend/core/config.py` (Modificar: Añadir secretos de JWT)
- `backend/core/security.py` (Nuevo: Lógica de hashing de contraseñas y firma de JWT)
- `backend/schemas/usuario.py` (Nuevo: Pydantic schemas exclusivos para login y registro)
- `backend/api/deps_auth.py` (Nuevo: Inyección de dependencias para validar la cookie y extraer el usuario actual)
- `backend/routers/auth.py` (Nuevo: Endpoints de autenticación)
- `backend/main.py` (Modificar: Registrar el router de auth)

## Secuencia de acción
1. Cargar las variables de entorno para criptografía (Secret Key, Algoritmo, Tiempo de expiración).
2. Crear las herramientas criptográficas en `core/security.py` (funciones para hashear contraseñas y generar tokens).
3. Definir los esquemas de Pydantic estrictos en `schemas/usuario.py` para bloquear *Mass Assignment* (ej. que alguien intente registrarse mandando `rol: "admin"`).
4. Construir la dependencia `get_current_user` en `deps_auth.py` que leerá la cookie, decodificará el JWT y buscará al usuario en SQLite.
5. Desarrollar los endpoints de Registro, Login (que setea la cookie) y Logout (que destruye la cookie).