# Comunicación entre microservicios

Se utiliza **Feign Client** para que los microservicios se comuniquen entre sí.

### Ejemplo:

`matriculas-servicio` se comunica con:

- `usuarios-servicio` para obtener datos del estudiante.
- `asignaturas-servicio` para verificar la asignatura.

Los Feign Clients simplifican las llamadas HTTP entre servicios usando interfaces.
