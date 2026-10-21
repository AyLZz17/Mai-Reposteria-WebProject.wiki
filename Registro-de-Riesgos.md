# Registro de Riesgos del Software

El **Registro de Riesgos** es el instrumento maestro de control donde se cataloga cada riesgo de forma detallada, registrando su causa raíz, impacto, valoración inherente (sin controles), medidas aplicadas, valoración residual (con controles) y el responsable directo de su seguimiento.

---

## 1. Tabla Maestra de Riesgos de Mai Repostería

| ID | Riesgo y Descripción | Categoría | Causa Raíz | Impacto Potencial | P(I) | I(I) | Sev. Inh. | Estrategia y Control Aplicado | P(R) | I(R) | Sev. Res. | Responsable |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **RT-01** | **Inconsistencia en Pedidos y Pagos**<br>Cobro realizado al cliente pero pedido no creado o pedido duplicado por reintentos. | Técnico / Transaccional | Latencia de red con pasarela de pagos o desconexión en webhook. | Pérdidas económicas, reclamos graves de clientes, reembolsos forzados. | 3 | 5 | 🔴 **15**<br>*(Crítico)* | Implementar Idempotency Keys en Frontend/Gateway y transacciones compensatorias. | 1 | 4 | 🟢 **4**<br>*(Bajo)* | Lead Backend & Arquitecto |
| **RS-01** | **Filtración de Datos de Clientes**<br>Exposición de datos personales (PII), teléfonos, direcciones de entrega o hashes. | Seguridad / Privacidad | Inyección SQL, endpoints desprotegidos o almacenamiento inseguro. | Sanciones legales por protección de datos, daño de marca irreparable. | 2 | 5 | 🟠 **10**<br>*(Alto)* | Encriptación en reposo/tránsito, DTOs con validación estricta y BCrypt/Argon2. | 1 | 4 | 🟢 **4**<br>*(Bajo)* | Ing. de Ciberseguridad |
| **RS-02** | **Ataques DoS / Fuerza Bruta en Login**<br>Saturación del API Gateway y servicio de autenticación por peticiones masivas. | Seguridad / Disponibilidad | Falta de cuotas o límites permisivos en endpoints públicos. | Indisponibilidad de la tienda web para usuarios legítimos. | 3 | 4 | 🟠 **12**<br>*(Alto)* | Rate Limiting con Redis en Gateway (`AUTH_RATE_LIMIT=10`), bloqueo temporal de IPs. | 1 | 3 | 🟢 **3**<br>*(Bajo)* | DevOps & Infraestructura |
| **RS-03** | **Fuga de Secretos en Repositorio**<br>Exposición de contraseñas de bases de datos o secretos JWT en GitHub. | Seguridad / Gobierno | Mala gestión de variables de entorno o archivos `.env` sin ignorar. | Acceso no autorizado a bases de datos PostgreSQL y suplantación de JWT. | 3 | 4 | 🟠 **12**<br>*(Alto)* | Git hooks (`git-secrets`), GitHub Secret Scanning, inyección de secretos vía CI/CD. | 1 | 3 | 🟢 **3**<br>*(Bajo)* | Líder Técnico & DevOps |
| **RI-01** | **Colapso del API Gateway o Redis**<br>Punto único de fallo que incomunica el Frontend con los servicios backend. | Infraestructura / Docker | Fuga de memoria o saturación por picos de tráfico en un solo contenedor. | Parálisis total de la tienda en línea y caída de todos los microservicios. | 2 | 5 | 🟠 **10**<br>*(Alto)* | Límites de recursos en Docker, Redis AOF persistente y Circuit Breakers. | 1 | 4 | 🟢 **4**<br>*(Bajo)* | DevOps & Backend Lead |
| **RO-01** | **Sobreventa de Productos (Overbooking)**<br>Venta múltiple de tartas o postres artesanales con existencias limitadas. | Operativo / Negocio | Condiciones de carrera en peticiones concurrentes al catálogo. | Cancelación de pedidos, frustración de clientes para eventos especiales. | 3 | 4 | 🟠 **12**<br>*(Alto)* | Bloqueo distribuido y reserva temporal de 15 minutos en Redis durante checkout. | 1 | 3 | 🟢 **3**<br>*(Bajo)* | Ing. Backend (Catálogo) |
| **RT-02** | **Pérdida de Carrito Activo**<br>Desaparición de pasteles personalizados seleccionados por el cliente. | Técnico / UX | Falla en persistencia de MongoDB o expiración abrupta de sesión. | Abandono de compra, fricción de usuario y pérdida de conversión. | 3 | 3 | 🟡 **9**<br>*(Medio)* | Almacenamiento espejo en `localStorage` + persistencia TTL en MongoDB. | 2 | 2 | 🟢 **4**<br>*(Bajo)* | Desarrollador Frontend |
| **RT-03** | **Desalineación de Contratos API**<br>Respuestas JSON backend modificadas que rompen componentes de Next.js. | Técnico / Integración | Despliegues no coordinados entre servicios y frontend. | Errores en pantalla, botones no interactivos, formularios rotos. | 3 | 3 | 🟡 **9**<br>*(Medio)* | Pruebas de contrato con OpenAPI, tipado estricto en TypeScript y CI. | 1 | 2 | 🟢 **2**<br>*(Bajo)* | Lead Fullstack |
| **RI-02** | **Corrupción o Borrado de Volúmenes**<br>Pérdida de datos históricos de usuarios, productos o compras en Docker. | Infraestructura / Datos | Comandos destructivos accidentales o fallos de almacenamiento host. | Pérdida irreparable de catálogo histórico y pedidos de clientes. | 1 | 5 | 🟡 **5**<br>*(Medio)* | Volúmenes nombrados protegidos y backups diarios automatizados (`pg_dump`). | 1 | 3 | 🟢 **3**<br>*(Bajo)* | DevOps / Administrador DB |
| **RI-03** | **Fallo en Healthchecks y Arranque**<br>Microservicios inician antes de que PostgreSQL o Mongo estén listos. | Infraestructura / Docker | Tiempos de respuesta lentos en inicialización de base de datos. | Caída cíclica de contenedores (*crash loop backoff*) durante el deploy. | 3 | 3 | 🟡 **9**<br>*(Medio)* | Reglas estrictas `condition: service_healthy` y aumento de retries a 10. | 1 | 2 | 🟢 **2**<br>*(Bajo)* | DevOps |
| **RO-02** | **Fallo de Notificación a Cocina**<br>Pedido confirmado pero no visualizado a tiempo por el personal de cocina. | Operativo / Producción | Falla en servicio de mensajería o WebSocket no reconectado. | Demoras en horneado y entregas tardías de pedidos especiales. | 2 | 3 | 🟡 **6**<br>*(Medio)* | Notificación por WebSocket + email de respaldo + timbre sonoro en web. | 1 | 2 | 🟢 **2**<br>*(Bajo)* | Ing. de Producto |

---

## 2. Convenciones y Simbología

- **P(I) / I(I):** Probabilidad e Impacto **Inherente** (sin la aplicación de controles).
- **Sev. Inh.:** Severidad Inherente calculada como $P(I) \times I(I)$.
- **P(R) / I(R):** Probabilidad e Impacto **Residual** (tras la aplicación de mitigaciones).
- **Sev. Res.:** Severidad Residual calculada como $P(R) \times I(R)$.
- **Rangos de Severidad:**
  - 🔴 **Crítico:** 15 – 25
  - 🟠 **Alto:** 10 – 14
  - 🟡 **Medio:** 5 – 9
  - 🟢 **Bajo:** 1 – 4

---

## 3. Estado de la Severidad Residual

Gracias a la implementación de los controles de arquitectura (Circuit Breaker, Idempotencia, Redis Rate Limiting, Contratos TypeScript y Healthchecks en Docker Compose), **el 100% de los riesgos críticos y altos se reducen a un nivel residual Bajo (🟢 ≤ 4)**, haciendo que el sistema sea apto para operación continua segura y confiable.

---

Para conocer cómo se auditan y supervisan estos riesgos a lo largo del tiempo, consulte [Monitoreo y Control](Monitoreo-y-Control).