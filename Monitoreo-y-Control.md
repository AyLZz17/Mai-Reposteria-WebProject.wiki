# Monitoreo y Control de Riesgos

El **Monitoreo y Control de Riesgos** es la disciplina continua que permite supervisar la efectividad de las medidas de respuesta, vigilar los disparadores de riesgo y detectar nuevas amenazas que surjan durante la evolución del software de **Mai Repostería**.

Los indicadores y umbrales de esta página son una propuesta de gestión; no están conectados a un sistema de alertas ni se miden automáticamente en la implementación actual. Los indicadores de pagos se reservan para una futura integración de cobro. El catálogo valida el stock al crear el pedido, pero la aplicación no descuenta inventario ni implementa reserva de unidades.

---

## 1. Indicadores Clave de Riesgo (KRI - Key Risk Indicators)

Para evaluar el estado de salud de la plataforma en tiempo real, se establecen los siguientes KRIs asociados a los riesgos identificados:

| Dominio | Indicador KRI | Umbral Normal | Umbral de Alerta | Acción Disparada |
| :--- | :--- | :---: | :---: | :--- |
| **Pedidos y Pagos** | Tasa de órdenes huérfanas (pago procesado sin pedido registrado en DB) | 0% | > 0.1% en 1 hora | Activar reconciliación automática e investigación inmediata con pasarela. |
| **Seguridad** | Intentos de autenticación fallidos por IP en 5 minutos | < 5 | ≥ 10 | Bloqueo automático temporal de IP y alerta en canal de seguridad. |
| **Rendimiento API** | Respuestas HTTP 5xx (500, 502, 504) devueltas por el API Gateway | < 0.5% | > 1.5% del tráfico | Notificación a guardia técnica; revisión de logs en microservicios afectados. |
| **Docker / Salud** | Tasa de reinicios no programados de contenedores (`restarts`) | 0 al día | ≥ 2 reinicios / 24h | Inspección de memoria (OOM Killer) y dependencias de base de datos. |
| **Caché y Carrito** | Latencia de lectura/escritura en Redis y MongoDB | < 15 ms | > 100 ms | Depuración de consultas lentas y verificación de consumo de memoria RAM. |
| **Catálogo** | Intentos de compra sobre productos con inventario cero (Overbooking) | 0 | ≥ 1 | Verificación de locks en Redis y ajuste de concurrencia en `catalogo-service`. |

---

## 2. Cadencia de Revisiones y Auditorías

El seguimiento de los riesgos se integra en las ceremonias habituales del equipo de desarrollo:

```mermaid
timeline
    title Ciclo de Revisiones de Riesgos - Mai Repostería
    Diario (Daily) : Verificación de alertas de Healthchecks y tasa de errores 5xx
    Semanal (Sprint) : Auditoría de dependencias (npm audit, Snyk) y logs de pasarela de pagos
    Mensual : Prueba de restauración de backups de DBs y simulacro de recuperación ante desastres
    Trimestral : Revisión y actualización del Registro de Riesgos y matriz de calor
```

1. **Revisión Diaria (Standup Técnico):** Detección temprana de anomalías en los contenedores Docker o errores no controlados reportados en el Frontend.
2. **Revisión Semanal de Seguridad y Deuda Técnica:** Análisis de alertas automáticas emitidas por GitHub Dependabot y escaneo de vulnerabilidades en imágenes Docker.
3. **Simulacro Mensual de Recuperación (Disaster Recovery):** Ensayo en entorno de pre-producción levantando los volúmenes de PostgreSQL y MongoDB a partir de los últimos volcados automáticos.
4. **Comité Trimestral de Riesgos:** Reevaluación de probabilidades e impactos con los líderes de producto y negocio de la repostería.

---

## 3. Protocolo de Gestión de Incidentes Críticos

Cuando un riesgo se materializa en un incidente en producción (e.g., caída del API Gateway o doble cobro a un cliente), se sigue el siguiente flujo de escalamiento:

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente / Sistema
    participant GW as API Gateway / Monitor
    participant OnCall as Ingeniero de Guardia
    participant Lead as Líder Técnico / Seguridad
    participant Biz as Soporte / Repostería

    Cliente->>GW: Anomalía detectada (e.g., Error 502 / Doble cobro)
    GW->>OnCall: Alerta KRI excedida (Slack / SMS)
    Note over OnCall: Fase 1: Triaje y Contención (< 15 min)
    OnCall->>Lead: Notificación de severidad y causa preliminar
    Note over Lead,OnCall: Fase 2: Erradicación y Despliegue de Hotfix
    Lead->>Biz: Comunicado para atención a clientes afectados
    Biz->>Cliente: Asistencia personalizada y compensación
    Note over Lead,OnCall: Fase 3: Post-Mortem y Actualización de Matriz
```

1. **Detección y Clasificación (0 a 15 min):** Identificación del servicio afectado y determinación del nivel de severidad (P1 a P4).
2. **Contención Inmediata:** Desvío de tráfico, reinicio controlado del contenedor Docker aislado o activación de página de mantenimiento amigable en el Frontend.
3. **Erradicación y Recuperación:** Aplicación del hotfix correspondiente o rollback a la última imagen Docker estable.
4. **Análisis Post-Mortem (Lecciones Aprendidas):** Elaboración de un informe de causa raíz (*Root Cause Analysis - RCA*) en un plazo no mayor a 48 horas tras el incidente, registrando las nuevas acciones preventivas en el [Registro de Riesgos](Registro-de-Riesgos).

---

Para conocer la asignación de personas y responsabilidades frente a estos procesos, consulte [Roles y Responsabilidades](Roles-y-Responsabilidades).