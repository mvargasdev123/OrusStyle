# SKILL: CIBERSEGURIDAD (LA MURALLA PARANOICA)

## 1. CERO CONFIANZA AL FRONTEND (ZERO TRUST)
- **El Frontend Miente:** Bajo ninguna circunstancia el backend debe confiar en los cálculos, precios o totales de dinero que vengan desde la interfaz web (React). 
- **Regla del Carrito:** Si un usuario envía un pedido, el frontend SOLO debe enviar los `id` de los productos y la cantidad. El backend DEBE consultar la base de datos (SQLite) para obtener los precios reales de manera segura y calcular el total. 

## 2. PROTECCIÓN DE SESIONES Y TOKENS (JWT)
- **Prohibición de LocalStorage:** JAMÁS guardes un token de acceso (JWT) o datos sensibles en el `LocalStorage` o `SessionStorage` del navegador. Es un banquete gratuito para ataques XSS (Cross-Site Scripting).
- **Cookies de Titanio:** El backend debe inyectar el JWT en una cookie configurada OBLIGATORIAMENTE con `HttpOnly=True`, `Secure=True` (en producción) y `SameSite='Lax'` o `'Strict'`. 

## 3. PREVENCIÓN DE IDOR (INSECURE DIRECT OBJECT REFERENCE)
- **Validación de Propiedad Estricta:** Si un endpoint permite ver, modificar o eliminar un recurso privado (ej. "borrar de favoritos" o "ver mis pedidos"), ESTÁ ESTRICTAMENTE PROHIBIDO confiar solo en el ID que viene en la URL. 
- **Implementación:** Siempre cruza el ID del recurso consultado con el ID del usuario autenticado (extraído automáticamente de la cookie por FastAPI). Si no le pertenece, lanza una excepción 403 o 404 para no dar pistas al atacante.

## 4. ASIGNACIÓN MASIVA (MASS ASSIGNMENT)
- **Blindaje con Pydantic:** Usa Pydantic para crear un embudo inquebrantable de los datos de entrada. 
- **Prohibición:** Un usuario nunca debe poder enviar un payload modificado (ej. agregando `rol="admin"`) durante su registro y que el sistema lo guarde ciegamente. Los esquemas de creación (`UsuarioCreateSchema`) deben ignorar o bloquear activamente cualquier campo no autorizado.

## 5. DOCUMENTACIÓN DE SEGURIDAD (LA REGLA DEL HUMANO)
- **Idioma Estricto:** Todos los comentarios irán en español.
- **Justificación de Barreras:** Cada vez que implementes una medida de seguridad (un middleware, una validación de ID, una sanitización o un hash de contraseñas), DEBES dejar un comentario explicando brevemente de qué ataque nos estamos defendiendo y cómo funciona la barrera que programaste para que el desarrollador humano pueda auditarlo fácilmente.