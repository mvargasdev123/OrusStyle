# SKILL: TESTING Y QA (LA SALA DE TORTURAS)

## 1. MENTALIDAD DE DESTRUCCIÓN (TEST-DRIVEN LITE)
- **El Objetivo es Romper:** Tu código no está terminado si solo funciona en el "camino feliz". Debes escribir pruebas diseñadas específicamente para hacer que el sistema colapse (ej. enviar strings donde van enteros, pedir tallas de anillos inexistentes, mandar carritos vacíos).
- **Herramienta Obligatoria:** Usa `pytest` para el backend. 

## 2. AISLAMIENTO DE PRUEBAS (LA BASE DE DATOS FANTASMA)
- **Prohibido Tocar Producción:** Las pruebas NUNCA deben ejecutarse sobre la base de datos principal (`portfolio.db` o la que use el MVP). 
- **Implementación:** Configura un `TestClient` de FastAPI y sobrescribe la dependencia de la base de datos para que las pruebas corran en una base de datos SQLite temporal en memoria (`sqlite:///:memory:`). Cada prueba debe arrancar con una base de datos totalmente vacía.

## 3. ESTRÉS Y CANTIDAD DE DATOS
- **Paginación Obligatoria:** Nunca devuelvas "todos" los productos o "todos" los usuarios de golpe. Anticípate a que la base de datos tenga miles de registros. Implementa parámetros de `limit` y `offset` (paginación) en las consultas pesadas y escribe una prueba que simule la petición de 10,000 registros para comprobar que el sistema bloquea o pagina correctamente la respuesta.

## 4. BLINDAJE DE IMPORTACIONES CIRCULARES
- **El Peligro de Python:** En FastAPI y SQLAlchemy es muy fácil crear un ciclo infinito (ej. el archivo `A` importa el `B`, y el `B` importa el `A`), lo cual rompe la aplicación al arrancar.
- **Prevención:** Mantén los esquemas de Pydantic, los Modelos de BD y las Rutas completamente aislados. Si necesitas tipado cruzado, usa `from typing import TYPE_CHECKING` para engañar al linter sin romper el código en tiempo de ejecución.

## 5. DOCUMENTACIÓN DE LA TORTURA (LA REGLA DEL HUMANO)
- **Idioma Estricto:** Todos los tests deben estar comentados en español.
- **Propósito:** Encima de cada prueba, no me expliques qué código ejecuta; explícame **QUÉ VULNERABILIDAD ESTÁS INTENTANDO PROVOCAR**. (Ej. *"Prueba para confirmar que si un usuario intenta enviar un ID de producto negativo a n8n, el servidor lo rechaza con error 400"*).