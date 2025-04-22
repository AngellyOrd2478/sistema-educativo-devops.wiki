# Microservicios

Este sistema está compuesto por los siguientes microservicios:

### 1. `usuarios-servicio`
- Registro e inicio de sesión de usuarios.
- Gestión de roles y autenticación con JWT.

### 2. `asignaturas-servicio`
- CRUD de asignaturas disponibles.

### 3. `matriculas-servicio`
- Registro de matrículas.
- Obtiene datos desde usuarios y asignaturas usando Feign.

### 4. `eureka-server`
- Descubrimiento de servicios.

### 5. `config-server`
- Configuración centralizada de todos los microservicios.

Opcional:
- `gateway-servicio`: para enrutar y filtrar peticiones.
