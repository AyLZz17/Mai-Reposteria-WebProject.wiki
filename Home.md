# Plan de Gestión de Riesgos de Software — Mai Repostería

Bienvenido a la documentación oficial del **Plan de Gestión de Riesgos de Software** para la plataforma web y comercial de **Mai Repostería**.

Este compendio establece las directrices, metodologías, evaluaciones y planes de contingencia orientados a mitigar fallos funcionales, vulnerabilidades de ciberseguridad, indisponibilidad en la infraestructura de contenedores y discrepancias en transacciones de pedidos y pagos dentro de la plataforma.

---

## 📚 Índice de Contenidos

1. [Introducción y Alcance](Introduccion-y-Alcance)  
   Propósito del plan, objetivos del sistema y alcance sobre el frontend (Next.js), microservicios, bases de datos y orquestación con Docker.

2. [Identificación de Riesgos](Identificacion-de-Riesgos)  
   Técnicas de levantamiento, categorización (técnica, operativa, seguridad, infraestructura) y desglose de eventos de riesgo potenciales.

3. [Análisis de Riesgos](Analisis-de-Riesgos)  
   Criterios de evaluación cualitativa y cuantitativa, escalas de Probabilidad (1-5) e Impacto (1-5), y cálculo del nivel de severidad.

4. [Matriz de Riesgos](Matriz-de-Riesgos)  
   Mapa térmico 5x5 de riesgos clasificados en niveles Bajo, Medio, Alto y Crítico, con su distribución visual.

5. [Plan de Respuesta](Plan-de-Respuesta)  
   Estrategias de mitigación, contingencia, evasión y transferencia para cada riesgo identificado en el ciclo de vida del software.

6. [Registro de Riesgos](Registro-de-Riesgos)  
   Tabla maestra con el inventario completo de riesgos (código, categoría, causas, consecuencias, evaluación inherente/residual y responsable).

7. [Monitoreo y Control](Monitoreo-y-Control)  
   Métricas e indicadores clave (KRI), cadencia de revisiones, auditorías periódicas y procedimientos ante incidentes.

8. [Roles y Responsabilidades](Roles-y-Responsabilidades)  
   Estructura organizacional, matriz RACI y funciones específicas del equipo de ingeniería, producto y seguridad.

9. [Glosario](Glosario)  
   Definición de términos técnicos, conceptos de ingeniería de software, seguridad de la información y términos de negocio aplicables a la repostería.

---

## 🎯 Contexto Operativo de Mai Repostería

La plataforma de **Mai Repostería** permite a los clientes explorar catálogos de repostería artesanal, personalizar pedidos, gestionar carritos de compras persistentes y tramitar pasarelas de pago de forma segura. 

La arquitectura técnica se compone de:
- **Frontend:** Aplicación web moderna en Next.js / React alojada en contenedor Docker.
- **API Gateway:** Enrutamiento centralizado con Spring Cloud Gateway, control de tasa (rate limiting con Redis) y validación perimetral de JWT.
- **Servicio de Usuarios (`users-service`):** Gestión de autenticación, autorización, perfiles y datos personales sobre PostgreSQL.
- **Servicio de Catálogo (`catalogo-service`):** Administración de productos, categorías, inventario y recetas sobre PostgreSQL y caché en Redis.
- **Servicio de Carrito y Pedidos (`cart-service`):** Gestión de carritos activos, transacciones de pedidos y sincronización sobre MongoDB y Redis.
- **Infraestructura:** Orquestación integral de servicios y bases de datos con Docker y Docker Compose.