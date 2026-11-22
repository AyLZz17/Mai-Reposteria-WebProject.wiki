# Plan de Gestión de Riesgos de Software — Mai Repostería

Bienvenido a la documentación del **Plan de Gestión de Riesgos de Software** para la plataforma web y comercial de **Mai Repostería**. Este plan reúne el alcance, los riesgos identificados, su evaluación, respuestas, monitoreo y responsables.

## Documentos del plan

1. [Introducción y Alcance](Introduccion-y-Alcance)
2. [Identificación de Riesgos](Identificacion-de-Riesgos)
3. [Análisis de Riesgos](Analisis-de-Riesgos)
4. [Matriz de Riesgos](Matriz-de-Riesgos)
5. [Plan de Respuesta](Plan-de-Respuesta)
6. [Registro de Riesgos](Registro-de-Riesgos)
7. [Monitoreo y Control](Monitoreo-y-Control)
8. [Roles y Responsabilidades](Roles-y-Responsabilidades)

## Contexto operativo

La plataforma permite explorar el catálogo, mantener carritos asociados a una cuenta, registrar pedidos para confirmación por WhatsApp y consultar su seguimiento. No procesa pagos ni envía automáticamente los pedidos a cocina. La arquitectura actual comprende:

- **Frontend:** Next.js 16 / React 19 en contenedor Docker.
- **API Gateway:** Spring Cloud Gateway / WebFlux, CORS, rate limiting con Redis, circuit breaker y validación JWT.
- **Users Service:** Java / Spring Boot; cuentas, roles y auditoría en PostgreSQL.
- **Catalog Service:** Node.js / Express; productos, categorías, portada y reseñas en PostgreSQL, con caché Redis.
- **Cart Service:** Node.js / Express; carritos y pedidos en MongoDB, con caché Redis.
- **Infraestructura:** Docker Compose y Caddy para proxy inverso y HTTPS.

Consulta las páginas enlazadas para ver el detalle de cada parte del plan. Los análisis y registros conservan escenarios prospectivos de la propuesta original, como pagos en línea y notificaciones automáticas. Esos componentes no están implementados; sus puntuaciones y acciones no deben interpretarse como métricas o controles activos sin una reevaluación.