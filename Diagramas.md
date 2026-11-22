# Diagramas

Las imágenes de esta página conservan diagramas conceptuales y flujos de diseño; no todos representan funciones implementadas. La arquitectura vigente se describe en [Arquitectura](Arquitectura) y en el [diagrama editable del repositorio](https://github.com/AyLZz17/Mai-Reposteria-WebProject/blob/main/docs/arquitectura-software-MAI.drawio).

## Diagrama de clases
El diagrama de clases muestra el modelo conceptual inicial y las entidades principales del dominio.

<img width="1831" height="1091" alt="diagrama_clases" src="https://github.com/user-attachments/assets/76295def-5c80-4321-a835-b4e99e93001c" />

## Diagrama ER
El diagrama ER representa el modelo de datos conceptual. En la implementación actual, usuarios y catálogo se guardan en bases PostgreSQL separadas; carritos y pedidos se guardan en MongoDB. No existe almacenamiento ni procesamiento de pagos en la aplicación.

<img width="1379" height="805" alt="diagrama_ER" src="https://github.com/user-attachments/assets/917fb32f-0018-4ebf-8162-6182e406a3d9" />

## Diagrama de secuencia
El diagrama de secuencia ilustra la interacción propuesta entre usuarios, frontend y servicios; el flujo de pedido implementado crea un ticket pendiente y requiere que el cliente envíe manualmente el mensaje preparado en WhatsApp.

<img width="1882" height="1231" alt="diagrama_secuencia" src="https://github.com/user-attachments/assets/39e924e0-424a-4421-acf5-e00fee09787c" />

## User flow cliente
El flujo del cliente representa la navegación, el carrito y el registro de un pedido para solicitar confirmación.

<img width="1400" height="2621" alt="01_user_flow_cliente" src="https://github.com/user-attachments/assets/a2ac4777-cffe-400e-a31a-64a26ff8366f" />

## User flow administradora
El flujo administrativo representa la gestión de catálogo, portada y pedidos; el panel actual también permite moderar reseñas y administrar roles.

<img width="1200" height="1451" alt="02_user_flow_administradora" src="https://github.com/user-attachments/assets/1b017c32-c399-49be-9b5a-bde1ac3388a2" />
