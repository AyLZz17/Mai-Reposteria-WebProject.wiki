# Identificación de Riesgos de Software

La identificación de riesgos es el proceso continuo y sistemático de descubrir, categorizar y documentar amenazas potenciales que podrían afectar la calidad, seguridad, disponibilidad o entrega del proyecto **Mai Repostería**.

---

## 1. Metodología de Levantamiento

Para garantizar una cobertura exhaustiva del sistema, el equipo de ingeniería y producto implementa las siguientes técnicas de levantamiento:

1. **Análisis de la Arquitectura de Microservicios:** Inspección de puntos únicos de fallo (SPOF) en la comunicación síncrona entre el Frontend, API Gateway, servicios backend (`users`, `catalog`, `cart`) y bases de datos.
2. **Modelado de Amenazas (STRIDE):** Evaluación de flujos de datos sensibles (datos del cliente, contraseñas, pagos, tokens JWT) frente a suplantación (*Spoofing*), manipulación (*Tampering*), repudio (*Repudiation*), divulgación de información (*Information Disclosure*), denegación de servicio (*Denial of Service*) y elevación de privilegios (*Elevation of Privilege*).
3. **Revisión de Dependencias y Configuraciones:** Auditoría de imágenes base de Docker, paquetes npm en Next.js, dependencias de Java/Spring/Node, y variables de entorno críticas en `docker-compose.yml`.
4. **Pruebas de Estrés y Concurrencia:** Simulación de picos de pedidos en días festivos (Día de la Madre, San Valentín, Navidad) para identificar cuellos de botella en Redis y Postgres.
5. **Sesiones de Lluvia de Ideas Técnicas:** Reuniones retrospectivas con desarrolladores y administradores de sistemas para evaluar escenarios de contingencia en despliegues.

---

## 2. Categorización de los Riesgos

Los riesgos del proyecto **Mai Repostería** se clasifican en cuatro categorías fundamentales:

```mermaid
graph TD
    R[Gestión de Riesgos Mai Repostería] --> RT[Riesgos Técnicos y Arquitectura]
    R --> RS[Riesgos de Seguridad y Datos]
    R --> RI[Riesgos de Infraestructura y Docker]
    R --> RO[Riesgos Operativos y de Negocio]
    
    RT --> RT1[Fallas de Sincronización en Carrito/Pedidos]
    RT --> RT2[Incompatibilidad Frontend-Gateway]
    
    RS --> RS1[Filtración de Datos de Clientes]
    RS --> RS2[Vulnerabilidad en Pasarela de Pagos]
    
    RI --> RI1[Colapso de Contenedores Docker]
    RI --> RI2[Corrupción de Volúmenes de Bases de Datos]
    
    RO --> RO1[Sobrevenda de Productos sin Stock]
    RO --> RO2[Retrasos en Liberación de Versiones]
```

---

## 3. Catálogo de Riesgos Identificados

A continuación se detallan los riesgos principales clasificados con sus códigos nemotécnicos:

### 3.1. Riesgos de Seguridad y Datos de Clientes (SEC)

* **RS-01: Filtración o exposición de datos personales y credenciales de clientes (PII).**
  * *Descripción:* Un atacante explota una inyección SQL o vulnerabilidad en `users-service`, o intercepta tráfico no cifrado, accediendo a nombres, direcciones físicas, teléfonos y hashes de contraseñas.
  * *Disparador:* Solicitudes anómalas a los endpoints de usuarios o uso de claves secretas predeterminadas en `JWT_SECRET`.

* **RS-02: Ataques de denegación de servicio y fuerza bruta en la autenticación.**
  * *Descripción:* Tráfico masivo automatizado hacia el endpoint `/api/v1/auth/login` que satura los hilos del API Gateway y `users-service`, impidiendo el acceso a clientes legítimos.
  * *Disparador:* Degradación del API Gateway o caída del contenedor de Redis encargado del rate limiting.

* **RS-03: Exposición de secretos y credenciales maestras en el repositorio de código.**
  * *Descripción:* Subida involuntaria de archivos `.env` o credenciales duras de Postgres/Mongo (`POSTGRES_PASSWORD: change-this-password`) al repositorio de GitHub.
  * *Disparador:* Análisis estático de código o alertas de dependabot/secret scanning de GitHub.

### 3.2. Riesgos Técnicos y de Integración (TEC)

* **RT-01: Inconsistencias en el procesamiento y cobro de pedidos (Doble Cobro o Pedido Huérfano).**
  * *Descripción:* Falla de red entre el webhook de la pasarela de pagos y el servicio de pedidos/carrito, cobrando al cliente pero sin generar la orden en el sistema.
  * *Disparador:* Reclamos de clientes con comprobante bancario sin confirmación de pedido en su perfil web.

* **RT-02: Pérdida o desincronización de carritos de compras activos en MongoDB/Redis.**
  * *Descripción:* Si el servicio `cart-service` pierde conectividad con MongoDB o el contenedor de Redis expira prematuramente la sesión, el cliente pierde los pasteles personalizados agregados al carrito.
  * *Disparador:* Aumento en la tasa de carritos abandonados involuntarios reportada en métricas web.

* **RT-03: Desalineación de contratos API entre Frontend (Next.js) y el API Gateway.**
  * *Descripción:* Despliegue de una nueva versión del backend con cambios en la estructura de payloads JSON de productos o pedidos que quiebra componentes de React en tiempo de ejecución.
  * *Disparador:* Errores tipo `TypeError: Cannot read properties of undefined` reportados en la consola del navegador.

### 3.3. Riesgos de Infraestructura y Contenedores Docker (INF)

* **RI-01: Colapso en cascada de microservicios por falla del API Gateway o Redis.**
  * *Descripción:* El contenedor `mai-api-gateway` se detiene o satura por falta de memoria; al ser el punto único de entrada, inhabilita el acceso completo a los servicios de usuarios, catálogo y carrito.
  * *Disparador:* Respuesta HTTP 502/504 Bad Gateway devuelta a los clientes del frontend.

* **RI-02: Corrupción o pérdida accidental de volúmenes persistentes de bases de datos.**
  * *Descripción:* Ejecución de comandos erróneos como `docker compose down -v` en el host de producción, eliminando los volúmenes `users_db_data`, `catalog_db_data` o `cart_db_data`.
  * *Disparador:* Desaparición repentina de tablas y colecciones al iniciar los contenedores.

* **RI-03: Fallo en los chequeos de salud (Healthchecks) durante el arranque de dependencias.**
  * *Descripción:* Los microservicios intentan iniciar antes de que las instancias de PostgreSQL y MongoDB hayan completado sus migraciones y estén listas (`service_healthy`), provocando salidas con error (*crash loop*).
  * *Disparador:* Reinicios continuos de contenedores visualizados en `docker ps`.

### 3.4. Riesgos Operativos y de Negocio (OPE)

* **RO-01: Sobreventa de productos de repostería de cupo limitado (Overbooking).**
  * *Descripción:* Múltiples clientes compran simultáneamente el último pastel disponible debido a falta de bloqueos transaccionales o concurrencia no controlada entre el catálogo y el carrito.
  * *Disparador:* Dos órdenes confirmadas para un único ítem en existencia física en la pastelería.

* **RO-02: Retrasos en la preparación y entrega por órdenes no notificadas al personal.**
  * *Descripción:* La orden de compra se procesa en base de datos pero el mecanismo de notificación a la cocina/administración falla, retrasando la entrega de pasteles para eventos especiales.
  * *Disparador:* Alerta de pedidos con tiempo de preparación excedido en el panel de control.

---

Para revisar cómo se ponderan y clasifican estos riesgos, continúe a [Análisis de Riesgos](Analisis-de-Riesgos).