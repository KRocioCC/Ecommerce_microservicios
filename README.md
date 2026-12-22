# Ecommerce - Microservicios

Sistema de comercio electrónico basado en una arquitectura de microservicios, desarrollado con Java, Spring Boot y Docker.

## Microservicios

- **api-gateway:** Punto de entrada para las peticiones del sistema.
- **config-data:** Almacena las configuraciones de los microservicios.
- **config-server:** Centraliza y distribuye las configuraciones.
- **discovery-server:** Permite el registro y descubrimiento de los servicios.
- **imagen-service:** Gestiona las imágenes de los productos.
- **inventory-service:** Gestiona el stock y la disponibilidad de productos.
- **notification-service:** Gestiona el envío de notificaciones.
- **order-service:** Gestiona los pedidos de los clientes.
- **product-service:** Gestiona el catálogo de productos.

## Tecnologías

- Java
- Spring Boot
- Spring Cloud
- Maven
- Docker y Docker Compose
- Git Submodules

## Clonar el proyecto

Cada microservicio mantiene su propio repositorio Git, integrado al repositorio principal mediante submódulos.

```bash
git clone --recurse-submodules https://github.com/KRocioCC/Ecommerce_microservicios.git
```



## Para abrir Keycloak
http://localhost:8080/admin/
SIOZsGBtgamWrNre2zcFOfBtcwoJQYHc