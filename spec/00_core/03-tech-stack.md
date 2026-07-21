# ORUS STYLE - TECH STACK Y RUTAS DE ESCALABILIDAD

## 1. BACKEND (EL MOTOR LÓGICO)
- **Lenguaje:** Python 3.10+
- **Framework Core:** FastAPI (Asincronismo extremo e inyección de dependencias nativa).
- **Validación y Tipado:** Pydantic v2 (El embudo estricto para toda entrada de datos).
- **Ruta de Escalabilidad (Despliegue):** Para el desarrollo local usaremos Uvicorn en modo recarga. Al pasar a producción, el servidor se envolverá obligatoriamente con Gunicorn usando *workers* de Uvicorn para exprimir cada gota de la CPU del servidor sin colapsar.

## 2. BASE DE DATOS Y ORM (LA BÓVEDA)
- **ORM:** SQLAlchemy 2.0 (Sintaxis declarativa moderna, nada de versiones antiguas).
- **Base de Datos MVP:** SQLite. Ideal para el modo "economía de guerra"; un archivo local rápido que no consume memoria extra en el servidor.
- **Migraciones:** Alembic.
- **Ruta de Escalabilidad (Despliegue):** Gracias a la implementación estricta del *Patrón Repository*, cuando el volumen de transacciones supere a SQLite, migraremos a PostgreSQL (desplegado en contenedor o AWS RDS) simplemente cambiando la cadena de conexión, sin tener que tocar ni una sola línea de la lógica de negocio de la API.

## 3. FRONTEND (LA INTERFAZ PREMIUM)
- **Framework:** React (Componentes funcionales modulares).
- **Construcción:** Vite (Tiempos de compilación instantáneos, cero Webpack).
- **Estado Global:** Zustand (Manejo del carrito de compras y sesiones con persistencia en `LocalStorage`).
- **UI / UX:** Tailwind CSS o CSS Modules (Pixel-perfect basado en Figma).
- **Animaciones (Premium):** Three.js (Solo para renderizados 3D del catálogo de joyas) y Framer Motion (Para micro-interacciones y transiciones fluidas de página).
- **Ruta de Escalabilidad (Despliegue):** El código se compilará (`npm run build`) para generar archivos estáticos puros. Se servirán de forma ultraligera; inicialmente desde el mismo servidor EC2, con posibilidad de llevarlos luego a un entorno Serverless (S3 + CloudFront) si el tráfico se dispara.

## 4. INTEGRACIONES Y AUTOMATIZACIÓN (EL EMBUDO DE VENTAS)
- **Orquestador Asíncrono:** n8n (Recibe webhooks silenciosos desde el backend para automatizar la gestión sin bloquear la UI del usuario).
- **Cierre de Ventas:** WhatsApp (Generación dinámica de enlaces `wa.me` con payloads pre-armados para el cobro contra entrega).

## 5. INFRAESTRUCTURA Y DESPLIEGUE (LA FORTALEZA EN AWS)
- **Entorno de Producción MVP:** Instancia AWS EC2 (Capa gratuita - 1GB RAM).
- **Aislamiento (Contenedores):** Docker y Docker Compose. Todo el ecosistema de OrusStyle se empaquetará en contenedores para el despliegue. Si compila y corre perfecto en Arch Linux, correrá exactamente igual en la nube, evitando la pesadilla de las dependencias globales.
- **Proxy Inverso:** Nginx. Actuará como el portero del servidor, manejando los certificados de seguridad SSL (HTTPS), sirviendo el frontend estático y enrutando de forma segura las peticiones `/api` hacia el contenedor de FastAPI.

## 6. DOCUMENTACIÓN Y PRESENTACIÓN VISUAL (EL ESCAPARATE)
- **Lenguaje de Documentación:** Markdown avanzado (MD). Se utilizará con rigor para crear el `README.md` principal, aplicando jerarquía visual, tablas y bloques de código coloreados.
- **Diagramación:** Mermaid.js (integrado en GitHub Markdown) para renderizar los diagramas de arquitectura de base de datos y flujos de n8n sin tener que exportar imágenes pesadas.
- **Sinergia con UI/UX:** El README debe heredar la elegancia del Figma proporcionado por la diseñadora. Las explicaciones técnicas deben estar acompañadas de capturas de pantalla (mockups) que demuestren que el frontend no solo funciona, sino que tiene una calidad premium.