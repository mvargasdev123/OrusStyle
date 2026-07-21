# Plan: Base de Datos (SQLite) y Modelos Base

## Enfoque técnico
El núcleo de almacenamiento de OrusStyle operará bajo un modelo de "economía de guerra" utilizando SQLite. Se implementará SQLAlchemy 2.0 para interactuar con la base de datos de manera orientada a objetos (ORM), asegurando el soporte nativo para hilos en FastAPI y forzando la integridad referencial. Además, se preparará el terreno arquitectónico para el Patrón Factory, utilizando una columna JSON para soportar la futura variedad de accesorios. Todo esto respetando una **modularidad extrema**, aislando cada modelo en su propio archivo para evitar cuellos de botella e importaciones circulares.

## Archivos a modificar y crear
- `backend/core/database.py` (Nuevo: Configuración del motor y sesión)
- `backend/models/base.py` (Nuevo: Clase declarativa base aislada)
- `backend/models/usuario.py` (Nuevo: Modelo de usuarios)
- `backend/models/producto.py` (Nuevo: Modelo de productos)
- `backend/models/favorito.py` (Nuevo: Modelo relacional intermedio)
- `backend/models/__init__.py` (Nuevo: Índice de exportación para Alembic)
- `alembic.ini` (Nuevo: Configuración de migraciones)
- `backend/alembic/env.py` (Nuevo: Entorno de migraciones conectado a SQLite)

## Secuencia de acción
1. Configurar el motor de conexión SQLAlchemy para SQLite en `core/database.py`.
2. Crear la clase declarativa base en `models/base.py`.
3. Desarrollar los modelos atómicos en sus respectivos archivos dentro de la carpeta `models/`.
4. Importar todos los modelos en `models/__init__.py` para que la metadata se consolide en un solo punto.
5. Configurar Alembic, apuntar a la metadata unificada y generar la migración fundamental (001_initial_schema).