# SKILL: ENTORNO Y GIT (SUPERVIVENCIA Y BLINDAJE)

## 1. EL ENTORNO VIRTUAL (REGLA DE VIDA O MUERTE)
- **Aislamiento Total:** ESTÁ ESTRICTAMENTE PROHIBIDO instalar librerías de Python de manera global. Hacerlo es la receta perfecta para romper dependencias a nivel de sistema operativo.
- **Activación Obligatoria:** Antes de ejecutar cualquier comando `pip install` o correr el servidor de FastAPI, el agente DEBE verificar que el entorno virtual (`venv`) esté activado y funcionando.

## 2. EL MURO DE FUEGO (.gitignore)
- **Paranoia de Secretos:** Antes de preparar cualquier archivo para el repositorio, el agente debe auditar que el archivo `.env` o cualquier archivo con llaves reales NO esté rastreado por Git. 
- **Bloqueos Obligatorios:** Asegúrate de que las carpetas basura, archivos locales y bases de datos JAMÁS toquen el repositorio público. Esto incluye estrictamente: `__pycache__/`, `node_modules/`, `venv/`, `.env`, y bases de datos locales (`*.db`, `*.sqlite3`).

## 3. GESTIÓN DE VARIABLES Y SECRETOS
- **Cero Hardcoding:** Está TERMINANTEMENTE PROHIBIDO escribir contraseñas, URLs de webhooks (n8n), o secretos JWT directamente en el código fuente de Python o React. Todo debe inyectarse a través del entorno.
- **El Gemelo Inofensivo (`.env.example`):** Cada vez que el proyecto requiera una nueva variable de entorno, el agente ESTÁ OBLIGADO a registrar el nombre de la variable en el archivo `.env.example` dejándola vacía o con un valor falso, para que el humano sepa qué falta configurar al clonar el proyecto.

## 4. RASTREO DE DEPENDENCIAS (QUE NO SE PIERDA NADA)
- **Sincronización Perfecta:** Si el agente instala una nueva librería (con autorización previa del usuario), DEBE actualizar inmediatamente el archivo correspondiente (`requirements.txt` en el backend o `package.json` en el frontend). Un entorno donde el código pide una librería que no está registrada en los requerimientos se considera un trabajo fallido y un entorno roto.

## 5. DOCUMENTACIÓN Y COMENTARIOS (LA REGLA DEL HUMANO)
- **Idioma Estricto:** Cualquier script de configuración de entorno, docker-compose (si aplica) o archivo de variables debe estar comentado en español.
- **Propósito del Comentario:** Explica QUÉ hace esa variable de entorno específica y DÓNDE debe el desarrollador humano conseguir ese dato (ej. *"URL del webhook de n8n para el carrito, se saca del panel de automatizaciones"*).