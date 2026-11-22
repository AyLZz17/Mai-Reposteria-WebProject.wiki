# Herramientas y tecnologías

Este inventario refleja las tecnologías que usa la implementación actual de MAI Repostería. No incluye propuestas que aún no forman parte del producto.

## Backend

| Servicio | Tecnología | Uso |
|---|---|---|
| Users Service | Java 21, Spring Boot | Registro, autenticación, JWT, roles y auditoría |
| API Gateway | Java 21, Spring Cloud Gateway / WebFlux | Enrutamiento, CORS, rate limiting, circuit breaker y validación JWT |
| Catalog Service | Node.js, Express | Catálogo, categorías, configuración de portada y reseñas |
| Cart Service | Node.js, Express | Carrito por cuenta, creación de pedidos y seguimiento |

Los servicios se comunican mediante HTTP/JSON dentro de la red de Docker Compose.

## Datos y caché

| Tecnología | Uso |
|---|---|
| PostgreSQL | Base de datos independiente para usuarios y para catálogo |
| MongoDB | Carritos y pedidos del Cart Service |
| Redis | Rate limiting de la Gateway y caché de catálogo/carrito |

## Frontend

| Tecnología | Uso |
|---|---|
| Next.js 16, React 19 y TypeScript | Aplicación web y rutas de la tienda |
| Tailwind CSS 4 | Estilos de la interfaz |
| ESLint | Verificación estática del frontend |

La autenticación visible en el frontend utiliza correo y contraseña. El backend además tiene un endpoint para validar un ID token de Google, pero la interfaz actual no ofrece un flujo de inicio de sesión con Google.

## Infraestructura y pruebas

| Herramienta | Uso |
|---|---|
| Docker Compose | Desarrollo y despliegue de frontend, proxy, gateway, microservicios y bases de datos |
| Caddy 2.10 | Proxy inverso y certificados HTTPS/ACME para el dominio configurado |
| Jest y Supertest | Pruebas de API del servicio de carrito |
| Node.js y PostgreSQL | Prueba de integración del catálogo (`npm run test:integration`) |
| JUnit / Spring Boot Test | Pruebas de Users Service y API Gateway |

El checkout registra el pedido y prepara un enlace/mensaje para WhatsApp. No hay integración de pasarela de pago, procesamiento de tarjetas, chat en tiempo real ni motor de recomendaciones en la implementación actual.
