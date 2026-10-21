# Glosario de Gestión de Riesgos

Definiciones de los términos técnicos utilizados en el plan de gestión de riesgos de **Mai Repostería**.

- **AOF (Append Only File):** Mecanismo de persistencia de Redis que registra las operaciones para facilitar la recuperación de datos.
- **API Gateway:** Punto de entrada que enruta solicitudes entre el frontend y los microservicios, y aplica controles perimetrales.
- **Circuit Breaker:** Patrón de resiliencia que detiene temporalmente llamadas a un servicio que falla para evitar fallos en cascada.
- **Contingencia:** Acciones de respuesta previstas para limitar el impacto cuando un riesgo se materializa.
- **DTO (Data Transfer Object):** Objeto que define y valida los datos intercambiados entre capas o servicios.
- **Healthcheck:** Comprobación automatizada que determina si un contenedor o servicio está listo y saludable.
- **Idempotencia:** Propiedad que permite repetir una solicitud sin duplicar su efecto, como procesar dos veces un mismo pago.
- **KRI (Key Risk Indicator):** Indicador clave que alerta sobre cambios en la exposición a un riesgo.
- **JWT (JSON Web Token):** Token firmado utilizado para transmitir afirmaciones de identidad y autorización.
- **PII (Personally Identifiable Information):** Información personal que permite identificar a una persona, como teléfono o dirección.
- **Rate limiting:** Control de frecuencia de solicitudes para limitar abuso o sobrecarga de un servicio.
- **RCA (Root Cause Analysis):** Análisis de causa raíz realizado después de un incidente para identificar factores y prevenir recurrencias.
- **RPO (Recovery Point Objective):** Máxima cantidad de pérdida de datos, medida en tiempo, aceptable tras una interrupción.
- **RTO (Recovery Time Objective):** Tiempo máximo objetivo para restaurar un servicio o sistema.
- **SAST (Static Application Security Testing):** Análisis estático del código para identificar problemas de seguridad sin ejecutar la aplicación.
- **SPOF (Single Point of Failure):** Componente cuya caída puede interrumpir un servicio o sistema completo.
- **STRIDE:** Modelo de amenazas que clasifica riesgos como suplantación, manipulación, repudio, divulgación, denegación de servicio y elevación de privilegios.
- **TTL (Time To Live):** Tiempo de vida tras el cual un dato o registro expira automáticamente.
- **Webhook:** Solicitud HTTP enviada por un servicio externo para notificar un evento, por ejemplo el resultado de un pago.

Para las responsabilidades del equipo y sus actividades de riesgo, consulta [Roles y Responsabilidades](Roles-y-Responsabilidades).