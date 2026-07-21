# ORUS STYLE - MISIÓN Y ALCANCE (CONSTITUCIÓN)

## 1. EL OBJETIVO SUPREMO
OrusStyle es una tienda virtual diseñada como un MVP (Producto Mínimo Viable) altamente optimizado, seguro y de bajo costo operativo. El objetivo principal es permitir la visualización de un catálogo de productos dinámico y canalizar las intenciones de compra hacia un embudo de conversión en WhatsApp, gestionado automáticamente por n8n.

## 2. LO QUE SÍ ES ESTE PROYECTO (DENTRO DEL ALCANCE)
- **Catálogo Dinámico:** Uso del Patrón Factory para soportar la creación de múltiples tipos de productos (anillos, cadenas, etc.) sin romper la base de datos.
- **Autenticación Blindada:** Sistema de usuarios (Roles: Anónimo, Cliente, Admin) con protección de sesiones mediante JWT en Cookies `HttpOnly`.
- **Carrito de Compras Persistente:** Manejo de estado global en el frontend (React/Zustand) persistido en `LocalStorage` para que el usuario no pierda su selección al recargar.
- **Integración con n8n:** El checkout no procesa tarjetas; en su lugar, el backend dispara un evento asíncrono hacia un webhook de n8n para automatizar el pedido por WhatsApp.
- **Economía de Guerra:** Infraestructura minimalista usando SQLite como base de datos principal, diseñada para correr eficientemente en la capa gratuita de AWS (1GB de RAM).
- **Análisis de Despliegue en Portafolio:** El agente tiene AUTORIZACIÓN EXPLÍCITA para acceder y analizar la estructura técnica del portafolio del desarrollador en `https://mvargasdev.online`. El único objetivo de este análisis es ayudar a planificar y ejecutar de manera correcta el despliegue (deploy) de OrusStyle dentro de esa infraestructura o enlazarlo adecuadamente, asegurando que se suba a producción sin generar conflictos con lo que ya está montado.

## 3. LO QUE NO ES ESTE PROYECTO (FUERA DEL ALCANCE - LÍMITES ESTRICTOS)
- **PROHIBIDO Pasarelas de Pago:** No se implementará Stripe, PayPal ni cobros directos en la plataforma. Todo es "pago contra entrega" coordinado vía WhatsApp.
- **PROHIBIDO IA Local o RAG:** No se intentará correr modelos de lenguaje ni bases de datos vectoriales en el servidor. Los recursos de la máquina virtual (EC2) están estrictamente reservados para FastAPI y React.
- **PROHIBIDO Over-Engineering:** No se implementarán arquitecturas de microservicios, clústeres de Kubernetes ni motores de bases de datos pesados (PostgreSQL/MySQL) en esta fase.

## 4. FILOSOFÍA DE DESARROLLO
- **Divide y Vencerás:** Modularidad extrema. Ningún archivo (router de FastAPI o componente de React) debe convertirse en un monolito inmanejable.
- **Seguridad por Defecto (Zero Trust):** El backend no confía en los precios ni en los cálculos del frontend. Las validaciones de propiedad (mitigación IDOR) son obligatorias en cada ruta.
- **Documentación para Humanos:** Todo el código complejo, patrones de diseño y medidas de seguridad deben incluir comentarios precisos en español explicando el *qué* y el *dónde* para el desarrollador humano.

## 5. EXCELENCIA TÉCNICA Y DEFENSA ACTIVA
- **Arquitectura Impecable (SOLID y POO):** El código debe reflejar los más altos estándares profesionales. Aplica estrictamente los principios SOLID y exprime los patrones avanzados de Programación Orientada a Objetos (interfaces, factorías, inyección de dependencias). Si una lógica se repite, abstráela de forma limpia; el código duplicado es el enemigo.
- **Anticipación de Desastres (Manejo de Errores):** Queda terminantemente prohibido usar bloques `try/except` genéricos y silenciosos. Analiza proactivamente todos los puntos de fallo posibles (ej. n8n no responde, la base de datos SQLite está bloqueada por escritura) y gestiónalos devolviendo respuestas HTTP controladas sin exponer la traza del error al cliente.
- **Mentalidad Ofensiva:** Programa pensando como el atacante. Cada endpoint, cada consulta a la base de datos y cada formulario debe construirse aplicando defensas proactivas. Asume por defecto que todo input externo es radiactivo y un intento directo de vulnerar el sistema.