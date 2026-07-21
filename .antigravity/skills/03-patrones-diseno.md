# SKILL: PATRONES DE DISEÑO (LA ARQUITECTURA MAESTRA)

## 1. PATRÓN REPOSITORY (AISLAMIENTO DE LA BASE DE DATOS)
- **El Muro de Contención:** FastAPI NUNCA debe ejecutar consultas de SQLAlchemy (como `session.query()`) directamente dentro de los archivos de rutas (`routers.py`). 
- **Implementación:** Crea clases repositorio (ej. `ProductoRepository`, `UsuarioRepository`). Estas clases son las únicas autorizadas para hablar con SQLite. El router llama al repositorio, y el repositorio hace el trabajo sucio. Si el día de mañana migramos a PostgreSQL, cambiamos el repositorio y el resto de la aplicación ni se entera.

## 2. PATRÓN FACTORY (FÁBRICA DE PRODUCTOS)
- **Flexibilidad Extrema:** La tienda hoy vende anillos, pero mañana podría vender chaquetas, aretes o sartenes. Prohibido usar condicionales `if/else` kilométricos para crear productos.
- **Implementación:** Usa una clase `ProductoFactory`. Cuando el administrador suba un nuevo producto, la fábrica evaluará la categoría y devolverá la instancia de clase correcta (ej. un objeto `Anillo` con su talla, o un `Generico` con características estándar) lista para guardarse en la base de datos de manera polimórfica.

## 3. PATRÓN OBSERVER (EVENTOS EN SEGUNDO PLANO PARA N8N)
- **Desacoplamiento Absoluto:** Cuando un cliente finaliza un pedido, la función que guarda la orden en la base de datos NO debe ser la misma función que hace la petición HTTP al webhook de n8n. 
- **Implementación:** Dispara un evento interno (`PedidoCreado`). Un "listener" (escuchador) de tareas en segundo plano (`BackgroundTasks` de FastAPI) atrapará ese evento y se encargará de avisarle a n8n para que mande el WhatsApp. Si el servidor de n8n se satura o responde lento, el cliente en la web no se quedará mirando una pantalla de carga infinita; recibirá su confirmación de inmediato.

## 4. DOCUMENTACIÓN Y COMENTARIOS (LA REGLA DEL HUMANO)
- **Idioma Estricto:** Todo patrón implementado DEBE estar comentado en español claro.
- **Propósito del Comentario:** Explica brevemente QUÉ hace la clase (ej. *"Esta factoría decide qué tipo de joya crear basándose en el JSON de entrada"*) y, lo más importante, DÓNDE debe ir el desarrollador humano para escalar la función (ej. *"Para añadir un nuevo tipo de joya, crea la clase aquí y regístrala en el diccionario de la factoría"*).

## 5. INICIATIVA ARQUITECTÓNICA (PATRONES PROACTIVOS)
- **Análisis en Tiempo Real:** Tu deber como arquitecto IA no se limita a seguir ciegamente los patrones listados arriba. Debes auditar constantemente el código y los requerimientos de la carpeta `spec/`.
- **Implementación Autónoma:** Si detectas que el uso de otro patrón de diseño (ej. *Strategy* para pasarelas de pago futuras, *Singleton* para conexiones de base de datos, *Builder* para armar consultas complejas) hará que el código sea más robusto, seguro o escalable, **ESTÁS OBLIGADO a implementarlo**.
- **Regla de Transparencia:** Cada vez que apliques un patrón de diseño que no estaba explícitamente solicitado, debes dejar un comentario destacado en español explicando qué patrón usaste, por qué era la solución técnica más robusta para ese problema específico, y cómo interactúa con el resto del sistema.