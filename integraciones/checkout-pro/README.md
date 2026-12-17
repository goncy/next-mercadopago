# Integración de Mercado Pago con Checkout Pro

En este ejemplo pagás para publicar un mensaje en un muro. Para probarlo solo necesitás tu **cuenta principal** de Mercado Pago. El token y la tarjeta de prueba están en la misma pantalla.

## Probar la integración

1. En [Mercado Pago Developers](https://www.mercadopago.com.ar/developers/panel/app), [creá una aplicación](../../configuracion/crear-aplicacion/README.md#a-mano) de **Checkout Pro** con la **API de Orders**. Entrá a `Inicio` y seleccioná **Prueba**.
2. [Cloná el proyecto](../../configuracion/clonar-aplicacion/README.md) y [exponé el puerto 3000](../../configuracion/exponer-puerto/README.md). En `integraciones/checkout-pro`, copiá `.env.example` a `.env.local`. En `MP_ACCESS_TOKEN` pegá el **Access Token** de `Credenciales de prueba` (arriba a la derecha) y en `APP_URL` la URL pública, sin la barra final.
3. Ejecutá `npm run dev` y abrí la URL pública en una ventana de incógnito. Escribí un mensaje, tocá **Enviar** y elegí **Tarjeta**. En el panel de la derecha, debajo del token, buscá **Tarjeta de prueba**, elegí `Pago aprobado (APRO)` y usá los datos que aparecen ahí.

![Checkout Pro en modo Prueba: credenciales y tarjeta a la derecha, y la pestaña Pagos de prueba en el centro](./screenshots/panel-prueba.png)

Cuando el pago se aprueba, Mercado Pago te devuelve al muro y vas a ver tu mensaje. También podés comprobar que figure como `Procesado` en **Pagos de prueba** en el panel.

![Mensaje publicado en el muro después de pagar](./screenshots/mensaje-pagado.jpg)

## Crear el pago

Al enviar el [formulario](./src/app/page.tsx), una Server Action crea el pago y te redirige a Mercado Pago:

```tsx
async function add(formData: FormData) {
  "use server";

  const message = formData.get("text") as string;
  const url = await api.message.submit(message);

  redirect(url);
}
```

En [`api.message.submit`](./src/api.ts) usamos [`Order.create`](https://www.mercadopago.com.ar/developers/es/reference/online-payments/checkout-pro/create-order/post) y devolvemos la `checkout_url`. Guardamos el mensaje en `description` (hasta 150 caracteres) y usamos `external_reference: "message"` para encontrarlo después.

## Recibir notificaciones

El [Route Handler](./src/app/api/mercadopago/route.ts) recibe el ID del pago de dos maneras:

- **Cuando volvés al muro (`GET`)**. Con `auto_return: "approved"`, Mercado Pago te redirige a la `success_url` que definimos al crear el pago y agrega `order_id` a la URL. Con esto alcanza para probar el ejemplo.
- **Por webhook (`POST`)**. Si cerrás la pestaña antes de volver, Mercado Pago igual puede avisarle al servidor. Para eso, [configurá las notificaciones](../../configuracion/webhook/README.md#a-mano) para el evento `Order (Mercado Pago)` en `<APP_URL>/api/mercadopago`.

## Verificar el pago y listar los mensajes

En ambos casos, [`api.payment.verify`](./src/api.ts) consulta el pago con nuestras credenciales. No alcanza con recibir un ID: solo actualizamos el muro si Mercado Pago confirma que el pago se procesó.

```ts
const order = await new Order(mercadopago).get({id});

if (order.status === "processed") {
  revalidateTag("messages", {expire: 0});
}
```

Al invalidar la caché, la próxima visita vuelve a ejecutar [`api.message.list`](./src/api.ts). Con `Order.search` buscamos los pagos procesados de los últimos 30 días marcados como `message` y mostramos sus descripciones. Así no necesitamos una base de datos y, aunque recibamos varias notificaciones por el mismo pago, el mensaje aparece una sola vez.

Antes de usar un webhook en producción, [verificá la firma de las notificaciones](https://www.mercadopago.com.ar/developers/es/docs/checkout-pro-orders/notifications).

## Video

[![Integrar pagos con Mercado Pago en Next.js](https://img.youtube.com/vi/BUHUW7tAr_Y/maxresdefault.jpg)](https://www.youtube.com/watch?v=BUHUW7tAr_Y)

El video usa una versión anterior de la API y del panel. Para configurar la prueba, seguí los pasos de arriba.

---

[Volver al inicio](../../README.md)
