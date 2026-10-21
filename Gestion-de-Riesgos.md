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

La plataforma permite explorar el catálogo de repostería artesanal, personalizar pedidos, usar carritos persistentes y procesar pagos. La arquitectura descrita en este plan comprende:

- **Frontend:** Next.js / React en contenedor Docker.
- **API Gateway:** Spring Cloud Gateway, rate limiting con Redis y validación perimetral de JWT.
- **Servicio de usuarios (`users-service`):** autenticación, autorización, perfiles y datos personales en PostgreSQL.
- **Servicio de catálogo (`catalogo-service`):** productos, categorías, inventario y recetas en PostgreSQL con caché Redis.
- **Servicio de carrito y pedidos (`cart-service`):** carritos y pedidos mediante MongoDB y Redis.
- **Infraestructura:** Docker y Docker Compose para orquestación de servicios y bases de datos.

Consulta las páginas enlazadas para ver el detalle de cada parte del plan. Esta sección se añade como documentación nueva; las páginas preexistentes de la wiki permanecen sin cambios.