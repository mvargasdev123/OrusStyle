# SKILL: PYTHON, FASTAPI Y PROGRAMACIÓN ORIENTADA A OBJETOS (OOP)

## 1. TIPADO ESTRICTO Y PYDANTIC
- **Regla Absoluta:** Prohibido usar variables sin tipar en Python. Cada función, parámetro y retorno debe tener su tipo definido (Type Hints).
- **Validación:** Usa Pydantic (v2) para TODO el intercambio de datos. Crea esquemas (Schemas) separados para la entrada de datos (`CreateSchema`), la salida (`ResponseSchema`) y la actualización (`UpdateSchema`). Nunca devuelvas el modelo de base de datos directamente al cliente.

## 2. ABSTRACCIÓN Y OOP (EL NÚCLEO)
- **Clases Abstractas:** Cuando diseñes sistemas que puedan tener múltiples variantes (como diferentes tipos de productos o métodos de notificación), DEBES usar el módulo `abc` de Python para crear clases abstractas. Define los métodos obligatorios que las clases hijas deberán implementar.
- **Herencia y Composición:** Prefiere la composición sobre la herencia profunda. Si usas herencia, mantenla a un máximo de un nivel de profundidad para evitar código espagueti.
- **Decoradores:** Úsalos estratégicamente para lógica transversal (ej. medir tiempos de ejecución, registrar logs de errores) sin ensuciar la lógica de negocio de los endpoints.

## 3. INYECCIÓN DE DEPENDENCIAS EN FASTAPI
- **Prohibición:** Nunca instancies clases pesadas, conexiones o verificaciones de seguridad directamente dentro del cuerpo de la función de una ruta (endpoint).
- **Mandato:** Usa SIEMPRE el sistema `Depends()` de FastAPI. 
- **Casos de uso obligatorios para `Depends()`:**
  - Extraer y validar el usuario actual desde el JWT.
  - Inyectar la sesión de la base de datos.
  - Inyectar las clases de los repositorios.

## 4. PRINCIPIOS SOLID
- **Single Responsibility (Responsabilidad Única):** Un endpoint de FastAPI solo debe recibir la petición, llamar a un servicio/repositorio y devolver la respuesta. La lógica de negocio NO vive en el archivo `routers.py`, vive en una capa de servicios.
- **Dependency Inversion (Inversión de Dependencias):** Los módulos de alto nivel (rutas) no deben depender de los módulos de bajo nivel (base de datos). Ambos deben depender de abstracciones (interfaces/clases abstractas).

## 5. ESTRUCTURA DE ARCHIVOS DE LA API (MODULARIDAD EXTREMA)
Para evitar archivos monolíticos e inmanejables, el backend se organizará en carpetas separadas por capa técnica. Cada funcionalidad tendrá su propio archivo pequeño y específico:
- `backend/routers/`: Aquí vivirán archivos como `router_productos.py`, `router_usuarios.py`. Usa `APIRouter` de FastAPI para luego importar todo ordenadamente en el `main.py`.
- `backend/schemas/`: Archivos pequeños por entidad, ej. `schema_productos.py`, `schema_auth.py`.
- `backend/services/`: Toda la lógica de negocio y cálculos aislados en archivos como `service_carrito.py` o `service_usuarios.py`.
- **Regla:** Ningún archivo de estas carpetas debe superar idealmente las 200 líneas. Si crece más, se debe subdividir.

## 6. DOCUMENTACIÓN Y COMENTARIOS (PARA HUMANOS)
- **Idioma Estricto:** Todo comentario dentro del código DEBE estar escrito en español claro y conciso.
- **Propósito del Comentario:** No me describas el código obvio (no pongas `// suma 1 a i` encima de un `i++`). Los comentarios deben explicar **QUÉ** hace esa pieza arquitectónica a nivel de negocio y **DÓNDE** debe ir el desarrollador humano si necesita modificar ese comportamiento. 
- **Cobertura Obligatoria:** Cada función, ruta (endpoint) o bloque de lógica compleja debe tener un pequeño bloque descriptivo explicativo justo arriba de su declaración.