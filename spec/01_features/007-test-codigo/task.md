# Tareas: Testing Integral y Prevención de Bugs

- [ ] 1. Instalar `pytest`, `pytest-asyncio` (si aplica) y `httpx` (para el TestClient) y actualizarlos en el `requirements.txt`.
- [ ] 2. Crear `backend/tests/conftest.py`. Implementar una *fixture* que cree un motor de SQLite `sqlite:///:memory:`, aplique `Base.metadata.create_all()` y genere un `TestClient` que sobrescriba la dependencia `get_db`.
- [ ] 3. Escribir `backend/tests/test_auth.py`: Crear test de registro exitoso, login exitoso (validando que se devuelva la cookie HttpOnly) y test de rechazo de credenciales incorrectas.
- [ ] 4. Escribir `test_auth_mass_assignment` para confirmar que no se pueden inyectar roles de administrador desde el registro.
- [ ] 5. Escribir `backend/tests/test_catalogo.py`: Crear productos simulados y verificar que el endpoint público los lista correctamente respetando los límites de paginación.
- [ ] 6. Escribir pruebas de permisos en `test_catalogo.py` comprobando que un usuario "cliente" reciba error 403 al intentar hacer `POST /catalogo`.
- [ ] 7. Escribir `backend/tests/test_checkout.py`: Enviar un payload de carrito con IDs falsos y confirmar que retorna HTTP 404 o 400.
- [ ] 8. Escribir el test supremo en `test_checkout.py` (Zero Trust) verificando que si se inyectan precios en el JSON, el backend calcula el total basado en la base de datos.
- [ ] 9. Ejecutar la batería completa con `pytest -v` y corregir cualquier código de la aplicación que falle.