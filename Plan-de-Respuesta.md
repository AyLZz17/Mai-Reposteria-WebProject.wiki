# Plan de Respuesta a los Riesgos

El **Plan de Respuesta a los Riesgos** define las estrategias operativas y técnicas para abordar cada amenaza identificada en el ecosistema de **Mai Repostería**, asignando acciones de mitigación preventiva, planes de contingencia reactivos y responsables directos.

---

## 1. Tipología de Respuestas

De acuerdo a las mejores prácticas de ingeniería de software, se aplican cuatro estrategias:
- **Mitigar (Reducir):** Aplicar controles arquitectónicos, validaciones o refactorizaciones para disminuir la probabilidad o el impacto.
- **Evitar:** Modificar el diseño o la configuración para erradicar la condición de riesgo.
- **Transferir:** Delegar la responsabilidad a un tercero especializado (e.g., pasarelas de pago certificadas PCI-DSS).
- **Aceptar:** Asumir el riesgo residual cuando el costo de mitigación supera el beneficio, manteniendo monitoreo constante.

---

## 2. Respuestas Detalladas por Dominio

### 2.1. Seguridad y Protección de Datos de Clientes

#### **RS-01: Filtración o exposición de datos personales y contraseñas (PII)**
- **Estrategia:** *Mitigar y Evitar*.
- **Acciones Preventivas (Mitigación):**
  - Implementar hashing de contraseñas con algoritmos modernos y adaptativos (BCrypt / Argon2 con factor de coste >= 12).
  - Cifrado en tránsito forzoso mediante TLS/HTTPS con certificados válidos en el API Gateway y Frontend.
  - Validación de esquemas estrictos de entrada con DTOs en `users-service` para neutralizar inyecciones SQL y parámetros maliciosos.
  - Políticas de enmascaramiento de datos personales en logs (no registrar teléfonos ni correos completos).
- **Plan de Contingencia (Reactivo):**
  - Aislamiento inmediato del contenedor `mai-users-service` ante indicios de intrusión.
  - Revocación global de sesiones y tokens JWT incrementando la versión del secret en Redis/DB.
  - Procedimiento de notificación a clientes y reseteo forzoso de claves.

#### **RS-02: Ataques de denegación de servicio (DoS) y fuerza bruta en autenticación**
- **Estrategia:** *Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - Configuración activa de **Rate Limiting** en el `api-gateway` utilizando Redis:
    - Límite de autenticación: 10 solicitudes por minuto, ráfaga máxima de 20 (`AUTH_RATE_LIMIT=10`, `AUTH_BURST_CAPACITY=20`).
    - Límite general: 50 solicitudes por minuto, ráfaga máxima de 100 (`GENERAL_RATE_LIMIT=50`).
  - Bloqueo temporal por IP tras 5 intentos fallidos consecutivos de login.
  - Integración de CAPTCHA invisible en el formulario de inicio de sesión de Next.js ante sospechas de botnets.
- **Plan de Contingencia (Reactivo):**
  - Escalado manual de la regla de rate-limit en Redis a través del API Gateway.
  - Bloqueo de subredes atacantes a nivel de firewall del servidor anfitrión.

#### **RS-03: Exposición de secretos y credenciales maestras en Git**
- **Estrategia:** *Evitar*.
- **Acciones Preventivas (Mitigación):**
  - Sustitución obligatoria de valores por defecto como `change-this-password` y `change-this-secret-at-least-32-bytes` por variables de entorno inyectadas en tiempo de ejecución o administradas mediante secretos de Docker.
  - Inclusión de archivos `.env`, claves privadas y certificados en `.gitignore`.
  - Configuración de hooks pre-commit (`git-secrets` o `trufflehog`) y activación de GitHub Secret Scanning.
- **Plan de Contingencia (Reactivo):**
  - Si un secreto llega al repositorio público o privado, considerarlo inmediatamente comprometido.
  - Rotar contraseñas de bases de datos PostgreSQL, llaves de Redis y regenerar la firma del token JWT en producción.
  - Reescritura del historial de Git con `git-filter-repo` si fuese estrictamente necesario.

---

### 2.2. Transacciones, Pedidos y Pagos

#### **RT-01: Inconsistencias en pedidos y pagos (Doble Cobro o Pedido Huérfano)**
- **Estrategia:** *Mitigar y Transferir*.
- **Acciones Preventivas (Mitigación):**
  - **Idempotencia Transaccional:** Cada orden de compra en el Frontend genera un `Idempotency-Key` (UUIDv4) enviado en el encabezado HTTP hacia el checkout, impidiendo cobros duplicados por clics repetidos del usuario.
  - **Patrón Outbox / Transacción Compensatoria:** Uso de webhooks asíncronos verificados con firma criptográfica desde la pasarela de pagos.
  - El cambio de estado del pedido a `CONFIRMADO_PAGADO` se realiza dentro de una transacción atómica; si falla la confirmación local, se despacha un reembolso automatizado o reintento estructurado (*exponential backoff*).
- **Plan de Contingencia (Reactivo):**
  - Panel de reconciliación financiera en el backend donde los administradores pueden conciliar pagos huérfanos con un solo clic.
  - Canal de soporte prioritario en WhatsApp y correo para clientes con alertas de pago inconsistente.

#### **RT-02: Pérdida o desincronización de carritos de compras activos**
- **Estrategia:** *Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - Doble persistencia en `cart-service`: almacenamiento primario en MongoDB (`mai-cart-db`) con índice TTL de 15 días y réplica en memoria en Redis para accesos ultra-rápidos.
  - Manejo de sincronización local en el Frontend: almacenamiento temporal en `localStorage` sincronizado periódicamente con el backend al autenticarse.
- **Plan de Contingencia (Reactivo):**
  - Mecanismo en el cliente Next.js que restaura el carrito desde el almacenamiento local si el backend reporta caída temporal del microservicio de carrito.

#### **RT-03: Desalineación de contratos API entre Frontend y Microservicios**
- **Estrategia:** *Evitar y Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - Especificación formal de APIs mediante OpenAPI (Swagger) y generación automática de tipos en TypeScript para el Frontend.
  - Pruebas de integración automatizadas (*Contract Testing*) ejecutadas en el pipeline de CI antes de autorizar fusiones a la rama principal.
  - Versionado explícito de rutas (`/api/v1/catalog`, `/api/v1/cart`).
- **Plan de Contingencia (Reactivo):**
  - Capacidad de Rollback rápido del contenedor `mai-frontend` a la imagen Docker previa mediante etiquetas semánticas (`v1.0.1` -> `v1.0.0`).

---

### 2.3. Infraestructura, Docker y Servicios

#### **RI-01: Colapso en cascada de microservicios por fallo del API Gateway o Redis**
- **Estrategia:** *Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - Patrón de **Circuit Breaker** (Resilience4j / Istio) en el API Gateway: si un servicio backend no responde, se devuelve una respuesta degradada controlada en lugar de agotar el pool de hilos.
  - Configuración de límites de memoria y CPU en `docker-compose.yml` (`deploy.resources.limits`) para evitar que un contenedor monopolice el sistema.
  - Persistencia de Redis configurada con AOF (`--appendonly yes`) para recuperación rápida de estado de cuotas y sesiones.
- **Plan de Contingencia (Reactivo):**
  - Política de reinicio automático `restart: unless-stopped` en todos los contenedores.
  - Script de arranque de emergencia para levantar instancias réplica del gateway en puertos auxiliares.

#### **RI-02: Corrupción o borrado de volúmenes persistentes Docker**
- **Estrategia:** *Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - Volúmenes con nombres dedicados (`users_db_data`, `catalog_db_data`, `cart_db_data`) separados de la estructura de código fuente.
  - Programación de respaldos diarios automáticos con `pg_dump` para PostgreSQL y `mongodump` para MongoDB, comprimidos y sincronizados hacia almacenamiento externo o bucket cifrado.
  - Restricción de permisos en el entorno de despliegue: prohibir el uso del flag `-v` en comandos `docker compose down`.
- **Plan de Contingencia (Reactivo):**
  - Procedimiento documentado de restauración de base de datos a partir del último dump válido en un tiempo objetivo de recuperación (RTO) inferior a 30 minutos.

#### **RI-03: Fallos en Healthchecks y dependencias durante el despliegue**
- **Estrategia:** *Evitar*.
- **Acciones Preventivas (Mitigación):**
  - Configuración minuciosa de directivas `depends_on` con condición `condition: service_healthy` en `docker-compose.yml` (validando `pg_isready` en Postgres y ping en Mongo/Redis).
  - Tiempos de reintento (`retries: 10`, `interval: 5s`) con umbrales suficientes para permitir la inicialización de esquemas SQL.
- **Plan de Contingencia (Reactivo):**
  - Verificación diagnóstica con `docker compose logs <servicio>` y reinicio granular del microservicio afectado sin apagar la base de datos.

---

### 2.4. Operación del Negocio de Repostería

#### **RO-01: Sobreventa de pasteles con stock limitado (Overbooking)**
- **Estrategia:** *Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - **Bloqueo Pesimista / Reserva Temporal:** Al iniciar el proceso de checkout en el carrito, se reserva el stock durante 15 minutos en Redis. Si el pago no concluye en dicho tiempo, la reserva se libera automáticamente.
  - Validación de stock a nivel de base de datos relacional con restricciones `CHECK (stock >= 0)` en `catalogo-service`.
- **Plan de Contingencia (Reactivo):**
  - Contacto telefónico prioritario con el cliente para ofrecer productos alternativos de igual o mayor valor o reembolso inmediato con cupón de descuento de disculpa.

#### **RO-02: Retrasos en la preparación por fallo de notificación a cocina**
- **Estrategia:** *Mitigar*.
- **Acciones Preventivas (Mitigación):**
  - Doble canal de notificación: registro en base de datos + emisión de evento por WebSocket al dashboard de cocina + copia por correo electrónico transaccional.
  - Sonido de alerta audible en la interfaz web de cocina ante cada pedido nuevo confirmado.
- **Plan de Contingencia (Reactivo):**
  - Revisión manual periódica cada 30 minutos de la lista de pedidos en estado `PAGADO` pendientes de preparación.

---

Para revisar la matriz consolidada con todas las variables, consulte el [Registro de Riesgos](Registro-de-Riesgos).