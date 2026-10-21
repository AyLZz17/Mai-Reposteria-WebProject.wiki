# Matriz de Riesgos

La **Matriz de Riesgos** de **Mai Repostería** proporciona una representación gráfica bidimensional (5x5) que correlaciona la **Probabilidad** de ocurrencia con la severidad del **Impacto**, permitiendo enfocar las prioridades estratégicas del equipo técnico.

---

## 1. Mapa de Calor (Matriz 5x5)

A continuación se muestra la distribución de los 11 riesgos identificados en el cuadrante de calor del proyecto:

| Probabilidad \\ Impacto | 1 - Insignificante | 2 - Menor | 3 - Moderado | 4 - Mayor | 5 - Catastrófico |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 - Muy Alta** | 🟡 5 | 🟠 10 | 🔴 15 | 🔴 20 | 🔴 25 |
| **4 - Alta** | 🟢 4 | 🟡 8 | 🟠 12 | 🔴 16 | 🔴 20 |
| **3 - Media** | 🟢 3 | 🟡 6 | 🟡 9<br>*(RT-02, RT-03, RI-03)* | 🟠 12<br>*(RS-02, RS-03, RO-01)* | 🔴 15<br>*(RT-01)* |
| **2 - Baja** | 🟢 2 | 🟢 4 | 🟡 6<br>*(RO-02)* | 🟡 8 | 🟠 10<br>*(RS-01, RI-01)* |
| **1 - Muy Baja** | 🟢 1 | 🟢 2 | 🟢 3 | 🟢 4 | 🟡 5<br>*(RI-02)* |

### Leyenda de Zonas de Riesgo:
- 🔴 **Zona Crítica (15 - 25):** Riesgo inaceptable; requiere planes inmediatos de contingencia y rediseño arquitectónico.
- 🟠 **Zona Alta (10 - 14):** Riesgo sustancial; medidas de control obligatorias y monitoreo diario.
- 🟡 **Zona Media (5 - 9):** Riesgo moderado; controles preventivos integrados en el roadmap regular.
- 🟢 **Zona Baja (1 - 4):** Riesgo asumible; vigilancia periódica sin impacto operativo grave.

---

## 2. Diagrama de Distribución Visual

```mermaid
quadrantChart
    title Distribución de Riesgos - Mai Repostería
    x-axis "Impacto Leve" --> "Impacto Crítico"
    y-axis "Baja Probabilidad" --> "Alta Probabilidad"
    quadrant-1 "Atención Crítica (Alta Prob / Alto Impacto)"
    quadrant-2 "Supervisión Preventiva (Alta Prob / Bajo Impacto)"
    quadrant-3 "Riesgos Menores (Baja Prob / Bajo Impacto)"
    quadrant-4 "Amenazas Severas (Baja Prob / Alto Impacto)"
    "RT-01 (Inconsistencias Pedidos/Pagos)": [0.90, 0.65]
    "RS-02 (Ataques DoS / Rate Limit)": [0.75, 0.60]
    "RS-03 (Fuga de Secretos en Git)": [0.72, 0.58]
    "RO-01 (Sobreventa de Productos)": [0.78, 0.62]
    "RT-02 (Pérdida Carrito)": [0.55, 0.55]
    "RT-03 (Desalineación API Frontend)": [0.52, 0.52]
    "RI-03 (Healthchecks de DBs)": [0.50, 0.50]
    "RS-01 (Filtración Datos Clientes)": [0.92, 0.35]
    "RI-01 (Colapso API Gateway/Redis)": [0.88, 0.38]
    "RO-02 (Fallo Notificación Cocina)": [0.52, 0.30]
    "RI-02 (Pérdida Volúmenes Docker)": [0.95, 0.15]
```

---

## 3. Resumen de Severidad de Riesgos

La concentración de riesgos en **Mai Repostería** refleja la naturaleza de una aplicación transaccional con datos sensibles de clientes y microservicios desacoplados:

1. **Riesgos Críticos (1):**
   - **RT-01:** Inconsistencias en pedidos y pagos. Representa el riesgo más grave porque involucra dinero de clientes y la promesa de entrega de postres y pasteles.
2. **Riesgos Altos (5):**
   - **RS-01:** Filtración de información personal y credenciales en `users-service`.
   - **RS-02:** Saturación y ataques DoS al gateway.
   - **RS-03:** Credenciales por defecto en variables de entorno o código fuente.
   - **RI-01:** Caída del punto central de comunicación (API Gateway o Redis).
   - **RO-01:** Sobreventa de pasteles con stock limitado debido a concurrencia.
3. **Riesgos Medios (5):**
   - **RT-02:** Pérdida de carritos activos en MongoDB.
   - **RT-03:** Incompatibilidad de modelos JSON entre Next.js y endpoints backend.
   - **RI-02:** Eliminación de volúmenes Docker de PostgreSQL o Mongo.
   - **RI-03:** Retrasos en el orden de levantamiento de contenedores dependientes.
   - **RO-02:** Notificaciones tardías para la elaboración en pastelería.
4. **Riesgos Bajos (0):**
   - Todos los riesgos identificados tienen una severidad residual mínima de nivel Medio debido a la naturaleza operativa de una tienda web comercial.

---

Para revisar las medidas de mitigación y contingencia formuladas para estos riesgos, pase a [Plan de Respuesta](Plan-de-Respuesta).