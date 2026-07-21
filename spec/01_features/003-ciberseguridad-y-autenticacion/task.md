# Tareas: Ciberseguridad y Auth JWT

- [ ] 1. Instalar `passlib[bcrypt]`, `python-jose` (o `pyjwt`), y actualizar el archivo `requirements.txt`.
- [ ] 2. Agregar `SECRET_KEY`, `ALGORITHM` (HS256) y `ACCESS_TOKEN_EXPIRE_MINUTES` en `backend/core/config.py` y actualizar el `.env.example`.
- [ ] 3. Crear `backend/core/security.py` con las funciones `get_password_hash(password)`, `verify_password(plain, hashed)` y `create_access_token(data)`.
- [ ] 4. Crear `backend/schemas/usuario.py` con los modelos `UsuarioCreate`, `UsuarioLogin` y `UsuarioResponse`.
- [ ] 5. Crear el endpoint `POST /register` en `backend/routers/auth.py` utilizando la dependencia de base de datos para guardar el usuario.
- [ ] 6. Crear el endpoint `POST /login` en `backend/routers/auth.py`. Debe verificar el hash y usar `response.set_cookie(...)` para inyectar el JWT en modo HttpOnly.
- [ ] 7. Crear `backend/api/deps_auth.py` y programar la función `get_current_user` que extraiga el token del objeto `Request.cookies` y lo valide.
- [ ] 8. Crear los endpoints `POST /logout` y `GET /me` (este último usando la dependencia `get_current_user`).
- [ ] 9. Registrar el router `auth.py` en `backend/main.py`.
- [ ] 10. Probar el flujo completo en Swagger (Registro -> Login -> Acceso a /me) para verificar que la cookie funciona.