# Informe de pruebas de MAI Repostería

**Fecha:** 22 de noviembre de 2026  
**Alcance:** FrontEnd, API Gateway, users-service, catalog-service, cart-service y stack Docker Compose.

> Este informe es una captura de una ejecución de QA aislada, no un indicador permanente del estado actual. En el checkout del repositorio revisado no están presentes `docker-compose.qa.yml` ni los scripts `qa/` enumerados más abajo; por ello, el entorno, la UAT pendiente y los resultados atribuidos a esos scripts no se pueden reproducir desde ese checkout y no se volvieron a ejecutar en esta revisión.

## Resumen ejecutivo

Las suites disponibles de carrito, catálogo, users-service y Gateway pasaron. El flujo integrado por API y el recorrido de compra con Chromium también pasaron en un stack QA aislado. La prueba de recuperación respondió 503 durante la caída y volvió a 200 al recuperar catálogo, conservando los datos de prueba.

Hay hallazgos que impiden dar por cerrada la validación: una segunda autenticación del mismo usuario en el mismo segundo responde 500; ESLint reporta 14 errores y 15 advertencias; `npm ci` detectó vulnerabilidades en las dependencias. El build de producción del frontend sí terminó correctamente.

UAT está **pendiente** de la revisión del usuario del negocio. La prueba de compatibilidad se limitó a Chromium en escritorio y a una ventana móvil simulada; no se probaron Firefox, Safari ni dispositivos físicos.

## Resultados automatizados

| Suite / nivel | Cobertura | Resultado |
|---|---|---|
| Cart service, unitarias/API | Salud, 404, token obligatorio y dueño del carrito derivado del JWT | **PASS**, 4/4 Jest; `npm run check` PASS |
| Catalog service, sanity | Comprobación de sintaxis de rutas, servicio y base de datos | **PASS**, `npm test` |
| Catalog service, integración | Registro/login, rol, CORS, rechazo sin autorización y CRUD de categorías/productos | **PASS**, `npm run test:integration` |
| Users service, integración | Contexto Spring, registro, hash BCrypt, login, JWT y PostgreSQL | **PASS**, 2/2 pruebas |
| API Gateway, integración | Carga del contexto Spring | **PASS**, 1 prueba |
| FrontEnd, lint | ESLint del proyecto | **FAIL**, 14 errores y 15 advertencias en `admin`, `contact`, `shop`, `CartProvider`, `OrderCheckout`, `OrderTicketPage`, `AuthContext` y `lib/api.ts` |
| FrontEnd, build | `next build` | **PASS**, compilación TypeScript y generación de 15 páginas |
| E2E API, sistema | Registro/login, roles, CORS, catálogo, carrito, stock, checkout, pedidos y permisos administrativos | **PASS**, script añadido en `qa/system-e2e.cjs` |
| E2E de navegador | Registro y consentimiento, catálogo, carrito, checkout/ticket, panel admin; Chromium escritorio 1365×900 y móvil 390×844 | **PASS**; sin errores JS y sin desbordamiento horizontal móvil |
| Recuperación | Detener catalog-service; consultar por Gateway; iniciarlo de nuevo y comprobar datos | **PASS**, 503 durante caída, 200 tras recuperación; el producto persistió |

Las pruebas de servicios y navegador se ejecutaron contra un stack Docker `mai-qa` con red, bases de datos y volúmenes separados. El stack activo de desarrollo/producción no se usó para pruebas destructivas.

## Rendimiento y seguridad

La carga aislada se ejecutó durante 15 segundos con seis workers sobre el endpoint de productos:

- 438 solicitudes, 29,2 solicitudes/s.
- Latencia: p50 4 ms, p95 17 ms, máximo 126 ms.
- Respuestas: 199 HTTP 200 y 239 HTTP 429; no hubo errores 5xx ni errores de conexión.
- Catalog-service aplica un límite de 200 solicitudes por ventana de 15 minutos. La prueba confirmó que se activa el límite; debe revisarse si esa cuota es adecuada para usuarios que comparten IP o pasan por un proxy.

Los casos de seguridad/API comprobaron contraseña incorrecta (401), carrito sin token (401), cliente intentando crear categorías (403), cliente intentando ver el detalle administrativo de un pedido (403), stock insuficiente (409), consentimiento inválido (400), cantidad inválida (400) y CORS para el origen QA. No se hizo pentest ni escaneo dinámico externo.

La instalación de dependencias reportó hallazgos de `npm audit`:

- FrontEnd: 11 (7 moderadas, 3 altas, 1 crítica).
- Cart service: 19 (18 moderadas, 1 alta).
- Catalog service: 1 alta.

Conviene revisar los avisos con `npm audit` por componente y actualizar dependencias de forma controlada antes del despliegue.

## Hallazgos que requieren atención

### 1. Login repetido puede responder 500

`qa/auth-repeat-login.cjs` hizo dos logins consecutivos con el mismo usuario: el primero respondió 200 y el segundo 500 por la restricción única de `refresh_tokens.token_hash`. El JWT de refresh se firma sin un identificador aleatorio y puede repetirse cuando se genera más de una vez durante el mismo segundo. Añadir un `jti` único al refresh token y dejar esta prueba como regresión pendiente de corrección.

### 2. Lint de FrontEnd falla

El build funciona, pero ESLint encontró 14 errores (principalmente actualizaciones de estado dentro de efectos y tipos `any`) y 15 advertencias. El detalle completo se puede reproducir con `cd FrontEnd && npm ci && npm run lint`.

### 3. Limitación de tasa en catálogo

La prueba alcanzó 429 al llegar a la cuota de 200 solicitudes por ventana. Antes de ajustar el límite en producción, hay que confirmar cómo el proxy y Gateway preservan la IP de cliente para que una IP compartida no agrupe tráfico de muchos clientes.

## Usabilidad y compatibilidad

El recorrido automatizado completó la tarea de compra y se comprobó la vista móvil en Chromium. La observación visual también confirmó que el banner de cookies ocupa una parte importante de la pantalla móvil; hasta elegir una opción puede cubrir acciones inferiores como el botón de checkout. La prueba continuó después de aceptar las preferencias. La evaluación de claridad y comodidad queda para UAT.

No hubo acceso a los navegadores abiertos ni control del escritorio físico del usuario desde esta sesión. Chromium se ejecutó dentro de un contenedor aislado; esto no equivale a probar Chrome/Edge/Firefox/Safari instalados en equipos reales.

## UAT pendiente

El usuario del negocio se ofreció a realizar UAT. El stack aislado está disponible en `http://localhost:18088` mientras el entorno QA siga levantado. La tienda tiene una categoría y un producto de muestra con imagen local. Se pueden registrar cuentas nuevas; los datos pertenecen solo a QA.

Checklist para aceptar o reportar hallazgos:

1. En móvil y escritorio, encuentra el producto y comprende precio, disponibilidad y acción para agregarlo.
2. Registra una cuenta, acepta términos/privacidad y vuelve a iniciar sesión.
3. Agrega el producto, cambia o elimina su cantidad y comprueba el total.
4. Abre checkout, completa entrega/recogida y consentimiento, genera el ticket y verifica que aparezca en “Seguir pedido”.
5. Indica si el banner de cookies tapa acciones o si algún paso/confianza del pedido resulta confuso.

El botón de WhatsApp prepara un mensaje externo: no es necesario enviarlo para esta prueba. Anota por cada paso **aceptado/rechazado**, dispositivo/navegador y comentario. La UAT se marcará completa cuando llegue esa respuesta humana.

## Artefactos citados en la ejecución registrada

Las rutas y el comando siguientes corresponden al entorno temporal de esa ejecución; no están disponibles en el checkout actual de `main`.

- `docker-compose.qa.yml`: overlay para puertos, contenedores y volúmenes separados.
- `qa/Caddyfile`: proxy HTTP QA para frontend y API.
- `qa/system-e2e.cjs`: flujo automatizado de sistema por API.
- `qa/browser-e2e.cjs`: recorrido automatizado de navegador Chromium y viewport móvil.
- `qa/auth-repeat-login.cjs`: reproducción del defecto de login repetido.
- `qa/load-test.cjs`: prueba de carga corta y configurable.

Para cerrar QA después de UAT, ejecuta `docker compose --env-file /tmp/mai-reposteria-qa.env -f docker-compose.yml -f docker-compose.qa.yml -p mai-qa down -v`. Esto elimina únicamente las bases de datos y volúmenes creados para QA.
