# Tareas: Base de Datos y Migraciones

- [ ] 1. Instalar `sqlalchemy`, `alembic` y guardar en `requirements.txt`.
- [ ] 2. Crear `backend/core/database.py` con el motor SQLite y la fábrica de sesiones, configurando el evento para forzar `PRAGMA foreign_keys=ON`.
- [ ] 3. Crear `backend/models/base.py` y definir la clase `Base` de SQLAlchemy.
- [ ] 4. Crear `backend/models/usuario.py` y estructurar la clase `Usuario`.
- [ ] 5. Crear `backend/models/producto.py` y estructurar la clase `Producto` incluyendo la columna JSON para atributos flexibles.
- [ ] 6. Crear `backend/models/favorito.py` y estructurar la clase `Favorito` con las Foreign Keys en cascada.
- [ ] 7. Crear `backend/models/__init__.py` e importar `Usuario`, `Producto` y `Favorito` para exponerlos.
- [ ] 8. Ejecutar `alembic init alembic` para crear la estructura de migraciones.
- [ ] 9. Modificar `alembic.ini` y `alembic/env.py` para inyectar la URL de SQLite y apuntar a `Base.metadata` desde el `__init__.py`.
- [ ] 10. Generar la primera migración con `alembic revision --autogenerate -m "Esquema inicial atomizado"`.
- [ ] 11. Aplicar la migración con `alembic upgrade head`.