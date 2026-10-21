# Roles y Responsabilidades en la Gestión de Riesgos

La gestión eficaz de riesgos exige una clara delimitación de funciones y responsabilidades entre los miembros del equipo multidisciplinario que construye, mantiene y opera la plataforma de **Mai Repostería**.

---

## 1. Definición de Roles del Proyecto

### 1.1. Product Owner / Gerente del Negocio
- **Responsabilidad Principal:** Garantizar que los riesgos técnicos no comprometan la viabilidad comercial de la repostería ni la satisfacción de los clientes.
- **Funciones:**
  - Validar los niveles de impacto financiero ante cancelaciones de pedidos o caídas de plataforma.
  - Priorizar historias de usuario relacionadas con mitigación de riesgos y ciberseguridad en el backlog del sprint.
  - Autorizar compensaciones a clientes ante incidentes de sobreventa o cobros duplicados.

### 1.2. Líder Técnico / Arquitecto de Software
- **Responsabilidad Principal:** Asegurar la solidez técnica, desacoplamiento y resiliencia de la arquitectura de microservicios y contenedores.
- **Funciones:**
  - Mantener actualizada la [Matriz de Riesgos](Matriz-de-Riesgos) y el [Registro de Riesgos](Registro-de-Riesgos).
  - Diseñar patrones de resiliencia (Circuit Breaker, Idempotencia, persistencia dual de carritos).
  - Supervisar la coherencia de contratos de API entre Frontend y Backend.

### 1.3. Desarrollador Frontend (Next.js / React)
- **Responsabilidad Principal:** Asegurar la experiencia de usuario segura, reactiva y tolerante a fallos en la interfaz web.
- **Funciones:**
  - Implementar manejo de errores amigable y mensajes claros cuando un servicio backend no responde.
  - Salvaguardar el carrito en el almacenamiento local ante pérdidas transitorias de conectividad.
  - Implementar validaciones de formulario para prevenir envíos accidentales dobles en el checkout.

### 1.4. Desarrollador Backend (Microservicios)
- **Responsabilidad Principal:** Garantizar la lógica de negocio robusta, integridad transaccional de pedidos y persistencia sin pérdidas.
- **Funciones:**
  - Implementar llaves de idempotencia en los endpoints de cobro y creación de pedidos.
  - Gestionar transacciones atómicas y bloqueos pesimistas en PostgreSQL y Redis para evitar sobreventa de stock.
  - Diseñar chequeos de salud (`/health` o endpoints similares) para orquestación.

### 1.5. Ingeniero DevOps / Infraestructura
- **Responsabilidad Principal:** Garantizar la disponibilidad, despliegue continuo, aislamiento y resiliencia de los contenedores Docker y redes internas.
- **Funciones:**
  - Configurar las directivas de salud, dependencias y límites de recursos en `docker-compose.yml`.
  - Administrar políticas de rate limiting y enrutamiento perimetral en el API Gateway y Redis.
  - Automatizar y verificar periódicamente los respaldos de las bases de datos PostgreSQL y MongoDB.

### 1.6. Especialista en Seguridad de la Información / QA
- **Responsabilidad Principal:** Salvaguardar la privacidad de datos personales de clientes y verificar la calidad del software antes de su puesta en producción.
- **Funciones:**
  - Auditar variables de entorno, evitando secretos quemados en el código fuente.
  - Realizar pruebas de penetración básicas y análisis estático de dependencias (SAST).
  - Validar que las contraseñas se almacenen adecuadamente con algoritmos de hashing seguros.

---

## 2. Matriz RACI de Gestión de Riesgos

La matriz RACI define la participación de cada rol frente a las actividades clave del marco de gestión de riesgos:
- **R (Responsible):** Quien ejecuta la tarea.
- **A (Accountable):** Quien rinde cuentas y aprueba el resultado final.
- **C (Consulted):** Quien es consultado para aportar información técnica o de negocio.
- **I (Informed):** Quien es informado sobre los resultados o avances.

| Actividad de Gestión de Riesgos | Product Owner | Líder Técnico | Dev Frontend | Dev Backend | DevOps | Seguridad / QA |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Identificación y Catalogación de Riesgos** | C | **A** | R | R | R | R |
| **Evaluación de Probabilidad e Impacto** | C | **A** | C | C | C | R |
| **Definición de Controles Preventivos** | I | **A** | R | R | R | C |
| **Respuesta ante Caída de Contenedores Docker** | I | C | I | C | **R / A** | I |
| **Respuesta ante Falla en Pedidos o Pagos** | C | **A** | C | R | C | C |
| **Respuesta ante Incidente de Seguridad / Fuga de Datos** | A | C | I | C | R | **R / A** |
| **Ejecución y Verificación de Backups de Bases de Datos** | I | C | I | I | **R / A** | C |
| **Auditoría Trimestral del Registro de Riesgos** | A | **R** | I | I | I | C |

---

Para clarificar cualquier concepto técnico empleado en este documento, revise el [Glosario](Glosario).