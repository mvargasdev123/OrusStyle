# Plan: Inicialización de API Backend (FastAPI) y Arquitectura Base

## Enfoque técnico
El objetivo es levantar el servidor principal de FastAPI con una arquitectura completamente modular. Se establecerá el punto de entrada (`main.py`), se configurarán las políticas de CORS para permitir la comunicación con el frontend (React), y se implementará la inyección de dependencias centralizada para gestionar las sesiones de la base de datos de forma segura (abrir y cerrar conexiones sin fugas de memoria). Además, se estructurará la carpeta de esquemas (Pydantic) de forma atómica para evitar archivos kilométricos.

## Archivos a modificar y crear
- `backend/main.py` (Nuevo: Instancia principal de FastAPI y CORS)
- `backend/core/config.py` (Nuevo: Manejo de variables de entorno básicas)
- `backend/api/dependencies.py` (Nuevo: Inyección de dependencias, ej. `get_db`)
- `backend/routers/health.py` (Nuevo: Endpoint de estado del servidor)
- `backend/schemas/__init__.py` (Nuevo: Preparación de la carpeta de esquemas)
- `backend/schemas/base.py` (Nuevo: Configuraciones base de Pydantic)

## Secuencia de acción
1. Configurar las variables de entorno base en `core/config.py`.
2. Crear la función generadora de sesiones de base de datos (`get_db`) en `api/dependencies.py`.
3. Inicializar la carpeta `schemas/` aislando configuraciones globales.
4. Crear el router de estado (`health.py`) para confirmar que el servidor responde.
5. Ensamblar `main.py` instanciando FastAPI, aplicando el middleware CORS y registrando el router de health.