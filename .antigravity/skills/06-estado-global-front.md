# SKILL: ESTADO GLOBAL DEL FRONTEND (EL CEREBRO DE REACT)

## 1. LIBERTAD DE HERRAMIENTAS (CON RESPONSABILIDAD)
- **Autonomía:** Tienes permiso para instalar la librería de manejo de estado que consideres más óptima, moderna y ligera (se sugiere fuertemente Zustand para este MVP, por su simplicidad).
- **Entorno Aislado:** Todas las instalaciones (`npm install`) DEBEN hacerse estrictamente dentro de la carpeta `frontend/`. Está prohibido alterar la configuración global del sistema del usuario.

## 2. ATOMICIDAD DEL ESTADO (CERO MONOLITOS)
- **Divide y Vencerás:** Igual que en el backend, no puedes tener un solo archivo gigante manejando todo. 
- **Separación de Dominios:** Crea "stores" separados según la responsabilidad. Por ejemplo, crea un `useCarritoStore` (para gestionar productos seleccionados y totales) en un archivo, y un `useAuthStore` (para saber si hay un usuario logueado) en otro archivo completamente distinto.

## 3. PERSISTENCIA INTELIGENTE Y SEGURA
- **El Carrito (Público y Persistente):** El estado del carrito de compras DEBE configurarse para guardarse automáticamente en el `LocalStorage` del navegador. Si el cliente cierra la pestaña por accidente (o por torpeza), al volver sus anillos deben seguir ahí. ¡No perdemos ventas!
- **La Sesión (Privada y Volátil):** Como dicta nuestro archivo de ciberseguridad, ESTÁ ESTRICTAMENTE PROHIBIDO guardar tokens o datos sensibles del usuario en el estado persistido con `LocalStorage`.

## 4. RENDIMIENTO Y RE-RENDERS
- **Selectores Estrictos:** Cuando un componente necesite leer el estado (ej. el icono del carrito en el menú superior), debe extraer ÚNICAMENTE el dato exacto que necesita (ej. la cantidad de items). Prohibido importar el objeto global entero, ya que eso causará que toda la página web se recargue visualmente cada vez que cambie cualquier cosa.

## 5. DOCUMENTACIÓN Y COMENTARIOS (LA REGLA DEL HUMANO)
- **Idioma Estricto:** Todo store, acción y lógica compleja debe ir documentada en español.
- **Propósito:** Explica brevemente QUÉ controla el store y DÓNDE debe tocar el humano para añadir nuevas acciones (ej. *"Store del carrito usando Zustand. Para añadir una nueva función de 'vaciar carrito', agrégala en la línea X de este mismo archivo"*).