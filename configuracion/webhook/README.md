# Configurar un webhook para recibir notificaciones de pago y suscripciones

Mercado Pago le manda un `POST` a tu servidor cuando cambia una operación, aunque el comprador cierre la pestaña. En el panel de Orders hay dos lugares con nombres parecidos:

- **Configuración de webhooks** (menú izquierdo): elegís la URL y los eventos.
- **Inicio → Webhooks** (pestaña central): [comprobás si llegaron](#4-comprobá-la-entrega).

![Configuración de webhooks en el menú izquierdo y Webhooks en las pestañas de Inicio](./screenshots/inicio.jpg)

Podés [configurarlo con el MCP](#con-el-mcp-de-mercado-pago) o seguir los pasos a mano. En ambos casos, levantá la aplicación y [exponé el puerto local](../exponer-puerto/README.md). El túnel tiene que ser público y seguir abierto durante la prueba.

## A mano

### 1. Elegí la aplicación y el entorno

Entrá a [Integraciones](https://www.mercadopago.com.ar/developers/panel/app). Elegí según las [credenciales](../credenciales/README.md) que copiaste a `.env.local`:

| Ejemplo | Aplicación | Entorno | Evento |
| --- | --- | --- | --- |
| Checkout Pro con Orders | La de tu cuenta principal, de donde copiaste las credenciales de prueba | Prueba | Order (Mercado Pago) |
| Marketplace | La del Marketplace, no la del creador de contenido | Producción de la cuenta vendedora de prueba | Order (Mercado Pago) |
| Suscripciones | La que creaste con la vendedora de prueba | Producción de esa cuenta de prueba | Planes y suscripciones |

**Producción de una cuenta de prueba** sigue usando dinero ficticio. No uses las credenciales de producción de tu cuenta real para este tutorial.

### 2. Guardá la URL y el evento

Abrí **Configuración de webhooks** y seleccioná el entorno arriba. Si ya ves **Eventos configurados**, tocá **Editar** para abrir el formulario. Si estás configurando tu primer webhook, pasá directamente al formulario.

![Resumen del webhook con el botón Editar arriba a la derecha](./screenshots/resumen.jpg)

En **URL de prueba** pegá el valor de `APP_URL` seguido de `/api/mercadopago`, sin duplicar la barra. Por ejemplo:

```text
APP_URL en .env.local    https://mi-tunel.example.com
URL en Mercado Pago     https://mi-tunel.example.com/api/mercadopago
```

Marcá solo el evento de tu integración. En Checkout Pro, elegí **Order (Mercado Pago)**, no **Seleccionar todos**, **Pagos (legacy)** ni **Pedidos comerciales**. Para Suscripciones, buscá **Planes y suscripciones**.

![Formulario de prueba con URL de ejemplo y Order marcado en Eventos recomendados](./screenshots/config.jpg)

Bajá hasta el final y tocá **Guardar**. Si volvés a **Eventos configurados**, comprobá la URL y el evento. No hace falta generar una nueva firma.

![Botones Guardar y Simular notificación al pie del formulario](./screenshots/guardar.jpg)

Si tu producto muestra **Webhooks → Configurar notificaciones**, elegí ahí el modo, la URL y el evento, y tocá **Guardar configuración**.

> [!NOTE]
> Los ejemplos de Checkout API y Bricks usan Payments y no incluyen una ruta `POST /api/mercadopago`. Si querés agregarles notificaciones, primero implementá esa ruta para `payment` y después seleccioná **Pagos**.

### 3. Simulá una notificación

Si estás en el resumen, volvé a **Editar**. Abajo, junto a **Guardar**, tocá **Simular notificación**.

1. En **URL**, verificá que esté seleccionado el endpoint de tu prueba.
2. En **Tipo de evento**, elegí el evento que guardaste.
3. En **Data ID**, ingresá el identificador del recurso. Para Checkout Pro, usá el ID de una orden de prueba de esa aplicación, no el número de la aplicación.
4. Tocá **Enviar** y revisá la respuesta.

![Simulador de prueba con Order seleccionado, campo Data ID y botón Enviar](./screenshots/simular.jpg)

Mirá la terminal donde corre Next.js. Deberías ver algo como `POST /api/mercadopago 200`. Si inventaste el ID, la consulta a Mercado Pago puede fallar aunque el `POST` haya llegado. En ese caso, repetí la prueba con una orden existente.

### 4. Comprobá la entrega

Hacé una operación de prueba. En **Inicio**, seleccioná el mismo entorno y abrí **Webhooks**. Buscá el ID del recurso y abrí la fila con la flecha de la derecha.

![Historial de Webhooks con fecha, estado HTTP, acción, evento e ID del recurso](./screenshots/historial.jpg)

En **Detalles de la notificación**, compará la acción y el `data.id` del **Body** con tu operación. **200 - Entregado** significa que el servidor respondió, no que el pago se aprobó. En esta captura, por ejemplo, se entregó una notificación de reembolso (`order.refunded`).

![Detalle de una notificación de reembolso entregada con HTTP 200](./screenshots/detalle.jpg)

<details>
<summary>¿No ves la notificación o recibís un error?</summary>

![Historial vacío y selector de fechas de Notificaciones enviadas](./screenshots/sin-envios.jpg)

| Qué ves | Qué revisar |
| --- | --- |
| El pago aparece en **Pagos de prueba**, pero no hay envíos | Revisá la aplicación, el entorno, el evento y los filtros de fecha. La vuelta del comprador es un `GET`, no un webhook. |
| No hay `POST` en la terminal | Comprobá que el túnel siga público, apunte al puerto correcto y no haya cambiado la URL. |
| `404` o `405` | Revisá la ruta y que la integración exporte `POST`. En Marketplace no uses la URL de OAuth que termina en `/connect`. |
| `500` | Revisá el error en la terminal, el ID y las credenciales. Después de corregirlo, seleccioná el envío y tocá **Reenviar notificaciones**. |

</details>

Las capturas del historial con envíos y del detalle son ejemplos de la documentación oficial de [Webhooks de Checkout Pro con Orders](https://www.mercadopago.com.ar/developers/es/docs/checkout-pro-orders/notifications) de Mercado Pago.

## Con el MCP de Mercado Pago

[Configurá el MCP](../mcp/README.md) y usá el prompt de tu integración o completá este con el evento de la tabla:

```text
Usando el MCP de Mercado Pago, configurá el webhook en <APP_URL>/api/mercadopago (tomá APP_URL de .env.local) para el evento <Order (Mercado Pago) | Planes y suscripciones>, en la aplicación cuyas credenciales están en .env.local. Si esa aplicación es de la vendedora de prueba, usá mercadopago-mcp-test-vendedor. Confirmame la aplicación y el entorno antes de guardar.
```

Después de hacer una operación de prueba:

```text
Usando el MCP de Mercado Pago, mostrame las últimas notificaciones de mi aplicación y, si alguna falló, explicame por qué.
```

---

[Volver al inicio](../../README.md)
