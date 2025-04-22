# Seguridad con JWT

### Flujo de autenticación

1. El usuario se registra en `/auth/register`.
2. Luego inicia sesión en `/auth/login` con su correo y contraseña.
3. El sistema responde con un **token JWT**.
4. Este token se debe incluir en la cabecera Authorization:
5. El token permite acceder a los endpoints protegidos según el rol (`USER`, `ADMIN`).
Los filtros de Spring Security validan el token y autorizan la solicitud.
