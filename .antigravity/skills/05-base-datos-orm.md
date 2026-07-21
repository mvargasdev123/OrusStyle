# SKILL: BASE DE DATOS Y ORM (EL CORAZÓN DE SQLITE)

## 1. MODO ECONOMÍA DE GUERRA (SQLITE)
- **Configuración Estricta:** Ya que usamos SQLite, debes configurar explícitamente el motor de SQLAlchemy para que permita el uso de Foreign Keys (`PRAGMA foreign_keys=ON`) y asegúrate de añadir `connect_args={"check_same_thread": False}` para que FastAPI no colapse con múltiples peticiones asíncronas.
- **Prohibición de Funciones Exclusivas:** No utilices funciones de base de datos que solo existan en PostgreSQL (como `JSONB` o funciones geoespaciales). Mantén los tipos de columnas compatibles con SQLite.

## 2. MODELOS DECLARATIVOS (SQLALCHEMY 2.0)
- **Sintaxis Moderna:** Usa exclusivamente la sintaxis de SQLAlchemy 2.0. Utiliza `Mapped` y `mapped_column` para definir los modelos. Prohibido usar la sintaxis obsoleta de la versión 1.4.
- **Aislamiento de Modelos:** Los modelos de la base de datos NO son esquemas de Pydantic. Nunca los mezcles ni los uses como respuesta de un endpoint de FastAPI sin pasarlos antes por un esquema de Pydantic.

## 3. EL PROBLEMA DE LA N+1 CONSULTA (CARGA PEREZOSA VS. ANSIOSA)
- **Rendimiento:** Cuando consultes un pedido y necesites también ver sus productos, NO dejes que SQLAlchemy haga consultas separadas por cada producto (Lazy Loading). Usa `joinedload` o `selectinload` (Eager Loading) para traer todo en un solo viaje a la base de datos y no saturar el archivo SQLite.

## 4. MIGRACIONES (ALEMBIC)
- **La Regla de Oro:** ESTÁ ESTRICTAMENTE PROHIBIDO usar `Base.metadata.create_all(bind=engine)`. 
- **Gestión de Cambios:** Cualquier cambio en la base de datos (añadir una tabla, cambiar una columna) debe hacerse generando una migración automática con Alembic. La IA debe dejar listas las configuraciones para que el humano solo tenga que correr `alembic upgrade head`.

## 5. DOCUMENTACIÓN (LA REGLA DEL HUMANO)
- **Idioma Estricto:** Todo modelo y relación debe ir comentado en español. 
- **Propósito:** Explica brevemente qué representa la tabla en el negocio de OrusStyle y cómo se relaciona con las demás (ej. *"Un Pedido tiene muchos Productos. Relación One-to-Many configurada con carga ansiosa"*).