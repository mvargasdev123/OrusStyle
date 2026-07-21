# SKILL: REACT, COMPONENTES Y DISEÑO UI/UX (FRONTEND PROFESIONAL)

## 1. EL FIGMA ES LA LEY (PIXEL PERFECT)
- **Cero Inventiva Visual:** El diseño, la paleta de colores, las tipografías y los espaciados vienen dictados por el diseño profesional de Figma. Tienes PROHIBIDO inventar estilos o improvisar paletas de colores. 
- **Tailwind CSS o CSS Modules:** Usa herramientas modernas y limpias para los estilos. Prohibido usar CSS en línea (inline styles) o archivos `.css` globales gigantescos que pisen las clases de otros componentes.

## 2. MODULARIDAD EXTREMA (DIVIDE Y VENCERÁS)
El frontend debe seguir una estructura estricta para no convertirse en código espagueti. Todo debe estar atomizado:
- `src/components/`: Componentes reutilizables y "tontos" (Botones, Tarjetas de Producto, Modales).
- `src/pages/` o `src/views/`: Vistas completas que agrupan componentes (ej. `Home.jsx`, `Catalogo.jsx`).
- `src/hooks/`: Toda la lógica pesada y llamadas a la API deben aislarse en Custom Hooks (ej. `useCarrito()`, `useProductos()`). El componente de React solo debe encargarse de pintar la pantalla, no de hacer matemáticas complejas.
- **Regla de Tamaño:** Ningún componente debe superar idealmente las 150-200 líneas. Si es más grande, divídelo en subcomponentes.

## 3. ANIMACIONES Y VIDA (INTERFACES PREMIUM)
- **Elementos 3D (Three.js / React Three Fiber):** Utilízalos EXCLUSIVAMENTE para renderizar modelos 3D complejos (como exhibiciones de anillos o joyas en la vista principal) o efectos visuales de fondo avanzados. No abuses de esto para no matar el rendimiento en dispositivos móviles.
- **Micro-interacciones y UI (Framer Motion / GSAP):** Para transiciones de página fluidas, apariciones de modales, efectos de *hover* en botones y animaciones del carrito de compras, utiliza librerías de animación de interfaz modernas. La página no puede sentirse estática; debe responder al usuario.

## 4. LIMPIEZA Y SEGURIDAD FRONTEND
- **Prevención XSS:** Prohibido usar `dangerouslySetInnerHTML` bajo cualquier circunstancia. Todo el input que venga del backend o del usuario debe ser tratado como radiactivo.
- **Renderizado Condicional Limpio:** No hagas anidaciones infinitas de operadores ternarios `? :`. Si la lógica de qué renderizar es compleja, sácala a una función auxiliar dentro del componente.

## 5. DOCUMENTACIÓN Y COMENTARIOS (PARA HUMANOS)
- **Idioma Estricto:** Todo comentario dentro del código DEBE estar escrito en español claro y conciso.
- **Propósito del Comentario:** No me describas el código obvio (no pongas `// suma 1 a i` encima de un `i++`). Los comentarios deben explicar **QUÉ** hace esa pieza arquitectónica a nivel de negocio y **DÓNDE** debe ir el desarrollador humano si necesita modificar ese comportamiento. 
- **Cobertura Obligatoria:** Cada función, ruta (endpoint), componente de React, Custom Hook o bloque de lógica compleja debe tener un pequeño bloque descriptivo explicativo justo arriba de su declaración.