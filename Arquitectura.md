# Arquitectura

## Visión general

La implementación actual es una tienda web compuesta por un frontend y tres microservicios de negocio, con una API Gateway y Caddy como proxy inverso. Docker Compose conecta los servicios a sus almacenes privados; el navegador no accede directamente a las bases de datos.

## Componentes implementados

| Componente | Tecnología | Responsabilidad y datos |
|---|---|---|
| Frontend | Next.js 16, React 19, TypeScript | Tienda, cuenta, carrito, pedidos, reseñas y panel de administración |
| Proxy inverso | Caddy 2.10 | Sirve la web, dirige `/api/*` a la Gateway y configura HTTPS/ACME para el dominio |
| API Gateway | Java 21, Spring Cloud Gateway / WebFlux | Enruta `/api/v1`, configura CORS, límites de solicitudes, circuit breakers, reintento GET y validación JWT |
| Users Service | Java 21, Spring Boot | Registro, login, tokens JWT, roles y auditoría; PostgreSQL `mai_users_service` |
| Catalog Service | Node.js, Express | Productos, categorías, portada y reseñas; PostgreSQL `mai_catalog_service` |
| Cart Service | Node.js, Express | Carritos y pedidos; MongoDB `mai_reposteria` |
| Caché y límites | Redis | Rate limiting de la Gateway y caché de catálogo/carrito |

El backend verifica tokens de acceso firmados con HS256. Users Service también expone un endpoint de login con token de Google; la interfaz frontend actual ofrece registro e inicio de sesión con correo y contraseña. Los cambios administrativos requieren rol `ADMIN` o `SUPER_ADMIN`.

## Flujo de pedido implementado

1. El cliente agrega productos al carrito de su cuenta.
2. Al registrar el pedido, Cart Service vuelve a consultar el catálogo para validar estado, stock y precio, y guarda el ticket, los datos de entrega y una copia de los precios en MongoDB.
3. El pedido queda en `PENDING_CONFIRMATION`. La aplicación prepara un mensaje con el ticket y los datos del pedido; el cliente debe revisarlo y enviarlo desde WhatsApp.
4. Administración confirma el pedido y actualiza manualmente su estado y fecha estimada. El cliente puede consultar el seguimiento sin exponer sus datos personales.

La aplicación no integra una pasarela de pago, chat en tiempo real ni recomendaciones automáticas. La validación de stock al crear el pedido no descuenta inventario.

## Persistencia y despliegue

- Users Service y Catalog Service tienen instancias PostgreSQL separadas.
- Cart Service guarda carritos y pedidos en MongoDB.
- Redis se usa para limitar solicitudes y para cachés; los servicios de catálogo y carrito pueden recurrir a su almacén principal si Redis no está disponible.
- Docker Compose define los servicios, las redes internas y los volúmenes persistentes. Caddy es el único componente que publica los puertos web 80 y 443.

## Diagrama de arquitectura

- [Vista textual y flujos](https://github.com/AyLZz17/Mai-Reposteria-WebProject/blob/main/docs/arquitectura-software.md)
- [Archivo editable de diagrams.net](https://github.com/AyLZz17/Mai-Reposteria-WebProject/blob/main/docs/arquitectura-software-MAI.drawio)
