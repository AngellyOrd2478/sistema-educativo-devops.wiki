# Docker y Docker Compose

Cada microservicio tiene su propio `Dockerfile`.

El archivo `docker-compose.yml` levanta:

- usuarios-servicio
- asignaturas-servicio
- matriculas-servicio
- mongo
- eureka-server
- config-server
- (opcional) gateway-servicio

### Comando para levantar todo:

```bash
docker-compose up --build
