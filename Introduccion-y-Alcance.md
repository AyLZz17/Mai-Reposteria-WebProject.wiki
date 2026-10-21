# Introducción y Alcance de la Gestión de Riesgos

La gestión integral de riesgos de software es un pilar estratégico dentro del ciclo de vida de desarrollo, despliegue y operación continua de la plataforma web de comercio electrónico **Mai Repostería**. Este documento define la justificación, los objetivos primarios y los límites operativos del marco de riesgos.

---

## 1. Propósito del Plan

El propósito fundamental de este plan es anticipar, evaluar, priorizar y mitigar amenazas que puedan comprometer la confidencialidad, integridad, disponibilidad, rendimiento o viabilidad comercial de la plataforma **Mai Repostería**. 

Al operar como una tienda en línea que maneja pedidos de repostería personalizados con tiempos estrictos de entrega, datos sensibles de clientes y transacciones financieras de pago, cualquier falla de software o de infraestructura repercute directamente en la reputación de la marca y la satisfacción del consumidor.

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
- Interfaz pública de navegación, catálogo de pasteles, tartas, postres y panes artesanales.
- Flujo interactivo del carrito de compras y checkout de pedidos.
- Autenticación del cliente (inicio de sesión, registro, recuperación de credenciales y perfil de usuario).
- Panel administrativo de gestión de productos y monitoreo de comandas.
- Comunicación asíncrona segura mediante cliente HTTP (Axios / Fetch) hacia el API Gateway.

### 3.2. Capa Perimetral y Enrutamiento (API Gateway)
- Punto de entrada unificado para clientes web y móviles (`http://localhost:8080`).
- Mecanismos de limitación de tasa (*Rate Limiting*) basados en Redis para prevenir ataques de denegación de servicio (DoS) y fuerza bruta en `/auth`.
- Enrutamiento dinámico hacia servicios internos sin exponer puertos directos de microservicios al exterior en producción.
- Validación de políticas de CORS (*Cross-Origin Resource Sharing*) y encabezados de seguridad HTTP.

### 3.3. Servicios de Negocio (Backend Microservicios)
- **Servicio de Usuarios (`users-service`):**
  - Registro, autenticación mediante tokens JWT y control de accesos basado en roles (RBAC).
  - Persistencia de perfiles en PostgreSQL (`mai-users-db`).
- **Servicio de Catálogo (`catalogo-service`):**
  - CRUD de productos, categorías, precios y disponibilidad en tiempo real.
  - Almacenamiento en PostgreSQL (`mai-catalog-db`) con capa de caché acelerada en Redis.
- **Servicio de Carrito y Checkout (`cart-service`):**
  - Persistencia de carritos activos y sesiones de compra en MongoDB (`mai-cart-db`).
  - Lógica de sincronización de ítems seleccionados, validación de caducidad de carritos y cálculo de totales antes del pago.

### 3.4. Infraestructura y Orquestación (Docker & Persistencia)
- Contenedores Docker definidos en `docker-compose.yml` (`mai-frontend`, `mai-api-gateway`, `mai-users-service`, `mai-catalog-service`, `mai-cart-service`, `mai-redis`, `mai-cart-db`, `mai-catalog-db`, `mai-users-db`).
- Red interna virtualizada (*bridge network*) para el aislamiento entre bases de datos y la red pública.
- Volúmenes persistentes (`users_db_data`, `catalog_db_data`, `cart_db_data`, `redis_data`) para prevenir pérdida catastrófica de información ante recreación de contenedores.
- Mecanismos de inicialización y chequeos de salud (*healthchecks*) automáticos.

---

## 4. Exclusiones del Alcance

Los siguientes elementos quedan fuera del alcance directo de este plan de riesgos de software, siendo gestionados por acuerdos de nivel de servicio (SLA) o normativas externas:
- Caídas generales en la infraestructura del proveedor de nube / hosting de terceros.
- Procesamiento interno bancario dentro de los servidores de la pasarela de pagos (Stripe, Wompi o PayPal), limitándonos a la integración del webhook y API del comercio.
- Logística física de preparación de la masa, horneado y distribución física de los pasteles en motocicleta o furgón (salvo la notificación digital del estado del pedido).

---

## 5. Próximos Pasos

Para conocer las amenazas identificadas y los métodos empleados para su levantamiento, consulte [Identificación de Riesgos](Identificacion-de-Riesgos).