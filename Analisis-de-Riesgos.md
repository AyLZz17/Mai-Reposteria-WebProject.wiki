# Análisis de Riesgos: Probabilidad e Impacto

El análisis de riesgos permite cuantificar y cualificar el nivel de severidad de cada riesgo identificado en el proyecto **Mai Repostería**, facilitando una priorización objetiva para la toma de decisiones y asignación de recursos técnicos.

---

## 1. Escala de Probabilidad

La probabilidad mide la frecuencia o verosimilitud de que un evento de riesgo se materialice durante el ciclo de vida del software o durante la operación en producción de la tienda web.

| Nivel | Clasificación | Frecuencia Estimada | Criterio Cualitativo / Escenario Mai Repostería |
| :---: | :--- | :--- | :--- |
| **1** | **Muy Baja** | Improbable (< 5% anual) | Requiere condiciones extremas o vulnerabilidades teóricas con defensas multicapa ya activas. |
| **2** | **Baja** | Poco Frecuente (5% - 20%) | Podría suceder esporádicamente bajo condiciones atípicas de red o picos inusuales de tráfico. |
| **3** | **Media** | Ocasional (21% - 50%) | Probable que ocurra al menos una vez durante campañas comerciales o actualizaciones mayores de código. |
| **4** | **Alta** | Frecuente (51% - 80%) | Muy probable que ocurra en días festivos o eventos de alta demanda si no hay controles activos. |
| **5** | **Muy Alta** | Casi Seguro (> 80%) | Deficiencia estructural o de configuración que ocurrirá de forma recurrente sin intervención inmediata. |

---

## 2. Escala de Impacto

El impacto cuantifica las consecuencias negativas en términos de pérdidas económicas, interrupción del servicio de venta, compromiso de datos confidenciales de clientes y daño a la imagen comercial de **Mai Repostería**.

| Nivel | Clasificación | Dimensión Económica / Operativa | Dimensión Técnica y de Seguridad |
| :---: | :--- | :--- | :--- |
| **1** | **Insignificante** | Pérdida nula o despreciable. Ningún retraso perceptible en entregas de repostería. | Detalle estético menor en frontend (Next.js) que no afecta flujos de compra ni datos. |
| **2** | **Menor** | Pérdidas económicas muy bajas. Afectación temporal a un único usuario resoluble con recarga. | Degradación leve en la velocidad de respuesta del catálogo sin caída de servicios. |
| **3** | **Moderado** | Pérdida moderada de ventas durante 1-2 horas. Reclamos puntuales de pedidos demorados. | Falla en un microservicio no esencial o pérdida de sesiones en carrito recuperables. |
| **4** | **Mayor** | Pérdida financiera notable. Parada prolongada de recepción de pedidos. Reclamos de cobro. | Falla general en API Gateway o inconsistencia transaccional en pasarela de pagos. |
| **5** | **Catastrófico** | Daño reputacional grave, sanciones legales por privacidad, cancelación masiva de pedidos. | Filtración masiva de datos personales de clientes, pérdida total de bases de datos de producción. |

---

## 3. Modelo de Cálculo de Severidad

El **Nivel de Severidad (Riesgo Inherente)** se calcula mediante el producto estándar:

$$\\text{Nivel de Riesgo (R)} = \\text{Probabilidad (P)} \\times \\text{Impacto (I)}$$

El resultado arroja una puntuación entre 1 y 25, categorizada en cuatro cuadrantes de atención:

| Rango de Puntuación | Nivel de Riesgo | Color Guía | Acción Requerida |
| :---: | :--- | :---: | :--- |
| **1 - 4** | **Bajo (Verde)** | 🟢 | **Aceptar y monitorear:** No requiere acciones correctivas inmediatas; se vigila en revisiones rutinarias. |
| **5 - 9** | **Medio (Amarillo)** | 🟡 | **Mitigar con procedimientos:** Se programan mejoras en sprints ordinarios y se refuerzan pruebas. |
| **10 - 14** | **Alto (Naranja)** | 🟠 | **Tratamiento prioritario:** Requiere plan de acción urgente y supervisión activa del líder técnico. |
| **15 - 25** | **Crítico (Rojo)** | 🔴 | **Atención inmediata / Bloqueante:** Compromiso intolerable para el negocio; detiene despliegues hasta ser resuelto. |

---

## 4. Evaluación de los Riesgos del Proyecto

Aplicando los criterios definidos sobre los riesgos identificados para la plataforma web:

| Código | Riesgo | Probabilidad (P) | Impacto (I) | Puntuación (P × I) | Nivel Resultante |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RS-01** | Filtración o exposición de datos personales y contraseñas de clientes | 2 | 5 | **10** | 🟠 **Alto** |
| **RS-02** | Ataques de denegación de servicio (DoS) y fuerza bruta en login | 3 | 4 | **12** | 🟠 **Alto** |
| **RS-03** | Exposición de secretos y credenciales en repositorios | 3 | 4 | **12** | 🟠 **Alto** |
| **RT-01** | Inconsistencias en pedidos y pagos (doble cobro / cobro sin orden) | 3 | 5 | **15** | 🔴 **Crítico** |
| **RT-02** | Pérdida de carritos activos y sesiones de compra | 3 | 3 | **9** | 🟡 **Medio** |
| **RT-03** | Desalineación de contratos API entre Frontend y Gateway | 3 | 3 | **9** | 🟡 **Medio** |
| **RI-01** | Colapso en cascada de microservicios por caída de Gateway/Redis | 2 | 5 | **10** | 🟠 **Alto** |
| **RI-02** | Corrupción o borrado accidental de volúmenes persistentes Docker | 1 | 5 | **5** | 🟡 **Medio** |
| **RI-03** | Fallo de arranque y condiciones de carrera en Healthchecks de DBs | 3 | 3 | **9** | 🟡 **Medio** |
| **RO-01** | Sobreventa de pasteles con stock limitado por concurrencia | 3 | 4 | **12** | 🟠 **Alto** |
| **RO-02** | Retraso en preparación por fallo de notificación a cocina | 2 | 3 | **6** | 🟡 **Medio** |

---

Para visualizar la distribución espacial de estos riesgos en un cuadrante bidimensional, consulte la [Matriz de Riesgos](Matriz-de-Riesgos).