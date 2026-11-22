# Introducción y Alcance de la Gestión de Riesgos

La gestión integral de riesgos de software apoya el desarrollo, despliegue y operación de la tienda web **Mai Repostería**. Este documento define la justificación, los objetivos primarios y los límites operativos del marco de riesgos para la implementación actual.

---

## 1. Propósito del Plan

El propósito fundamental de este plan es anticipar, evaluar, priorizar y mitigar amenazas que puedan comprometer la confidencialidad, integridad, disponibilidad, rendimiento o viabilidad comercial de la plataforma **Mai Repostería**.

La tienda mantiene cuentas, carritos, datos de entrega y pedidos. El pedido se registra para confirmación manual por WhatsApp; el sitio no procesa pagos ni comunica automáticamente la orden a cocina o a una pasarela.

---

## 2. Objetivos del Plan de Riesgos

1. **Asegurar la Continuidad del Negocio:** Minimizar el tiempo de inactividad de la tienda virtual ante fallas en los contenedores Docker o problemas en las dependencias de red interna.
2. **Salvaguardar la Información del Cliente:** Proteger información personal identificable (PII), credenciales de acceso y registros de compras conforme a normativas de privacidad de datos.
3. **Garantizar la Integridad Transaccional:** Prevenir inconsistencias entre el cálculo de pedidos, inventario reservado en carrito y cobros procesados en pasarelas de pago.
4. **Optimizar la Resiliencia de la Arquitectura:** Fortalecer el acoplamiento desacoplado entre el API Gateway, microservicios backend y las bases de datos (PostgreSQL, MongoDB, Redis).
5. **Establecer Cultura Preventiva:** Facilitar procedimientos claros de contingencia y roles definidos para mitigar incidentes antes de que impacten al cliente final.

---

## 3. Alcance del Sistema y Componentes Críticos

El alcance de este plan cubre la totalidad del ecosistema tecnológico del proyecto **Mai-Reposteria-WebProject**, dividido en los siguientes dominios:

### 3.1. Frontend Web (Next.js / React)
- Interfaz pública de portada, catálogo y búsqueda de productos.
- Registro e inicio de sesión con correo y contraseña; el frontend no ofrece actualmente login con Google.
- Carrito por cuenta, checkout para registrar pedidos, historial y seguimiento de pedidos.
- Reseñas de productos y panel administrativo para catálogo, portada, pedidos, reseñas, roles y auditoría.
- Solicitudes HTTP a la API Gateway en `/api/v1`.

### 3.2. Capa Perimetral y Enrutamiento (API Gateway)
- Caddy sirve el frontend y enruta `/api/*` a la API Gateway; HTTP/HTTPS se publica en los puertos 80/443.
- La Gateway enruta `/api/v1/auth` y `/api/v1/users` a Users Service, `/api/v1/catalog` a Catalog Service y `/api/v1/cart` a Cart Service.
- CORS, rate limiting con Redis, circuit breakers, reintentos limitados a GET y validación de tokens JWT.
- Los servicios y las bases de datos no publican puertos en el host, excepto PostgreSQL para acceso local a herramientas de desarrollo.

### 3.3. Servicios de Negocio (Backend Microservicios)
- **Servicio de Usuarios (`users-service`):**
  - Registro, inicio de sesión, emisión/verificación de JWT, roles y auditoría administrativa.
  - Persistencia en PostgreSQL (`mai_users_service`); hay un endpoint backend de login con Google.
- **Servicio de Catálogo (`catalogo-service`):**
  - Productos, categorías, configuración de portada y reseñas moderadas.
  - PostgreSQL (`mai_catalog_service`) y caché Redis.
- **Servicio de Carrito y Pedidos (`cart-service`):**
  - Carritos autenticados y pedidos en MongoDB (`mai_reposteria`); Redis se usa como caché del carrito.
  - Al registrar un pedido valida precio, estado y stock del catálogo y guarda una copia del precio; no descuenta inventario.
  - Seguimiento público por ticket sin exponer los datos personales del cliente.

### 3.4. Infraestructura y Orquestación (Docker & Persistencia)
- Docker Compose ejecuta Caddy, frontend, gateway, tres servicios de negocio, PostgreSQL, MongoDB y Redis.
- Los servicios y almacenes se comunican en la red interna de Docker; Caddy es el punto de entrada web.
- Volúmenes persistentes para bases de datos, Redis y estado ACME de Caddy.
- Healthchecks en las bases de datos y Redis; las aplicaciones dependen de sus almacenes al iniciar.

---

## 4. Exclusiones del Alcance

Los siguientes elementos no están implementados en la aplicación actual y quedan fuera del alcance técnico de este plan:
- Caídas generales en la infraestructura del proveedor de nube / hosting de terceros.
- Pasarelas de pago, procesamiento bancario y webhooks de cobro.
- Chat, recomendaciones automáticas y notificaciones automáticas a cocina o clientes.
- Logística física de preparación y entrega de los productos; el estado del pedido lo actualiza manualmente administración.

---

## 5. Próximos Pasos

Para conocer las amenazas identificadas y los métodos empleados para su levantamiento, consulte [Identificación de Riesgos](Identificacion-de-Riesgos).