# Configurar un webhook para recibir notificaciones de pago y suscripciones

Para poder configurar un webhook en Mercado Pago, primero necesitamos [exponer nuestro puerto en local hacia internet](../exponer-puerto/README.md). Si todavía no lo hiciste, hacelo y volvé.

Podés hacerlo de dos formas: **a mano**, siguiendo los pasos de abajo, o **con el MCP de Mercado Pago**: [configurá el MCP](../mcp/README.md) y copiá este prompt en tu agente.

```text
Usando el MCP de Mercado Pago, configurá el webhook en <APP_URL>/api/mercadopago (tomá APP_URL de .env.local) para los eventos de <Order (Mercado Pago) | Pagos | Planes y suscripciones>, en la aplicación cuyas credenciales están en .env.local. Si esa aplicación es de la vendedora de prueba, usá mercadopago-mcp-test-vendedor.
```

Después de hacer un pago de prueba podés pedirle que revise si las notificaciones llegaron:

```text
Usando el MCP de Mercado Pago, mostrame las últimas notificaciones de mi aplicación y, si alguna falló, explicame por qué.
```

## A mano

Abrí tu aplicación en [Integraciones](https://www.mercadopago.com.ar/developers/panel/app) y entrá en **Configuración de webhooks**.

![Configuración de webhooks en el menú izquierdo y Webhooks en las pestañas de Inicio](./screenshots/inicio.jpg)

Elegí **Prueba** para Checkout Pro. Si usás las credenciales de producción de una cuenta de prueba, elegí **Producción**. Si ya hay eventos configurados, tocá **Editar**.

![Resumen del webhook con el botón Editar arriba a la derecha](./screenshots/resumen.jpg)

Pegá la URL de `APP_URL` seguida de `/api/mercadopago`, marcá el evento y tocá **Guardar**.

- Checkout Pro y Marketplace: **Order (Mercado Pago)**.
- Checkout API y Bricks: **Pagos**.
- Suscripciones: **Planes y suscripciones**.

![Formulario de prueba con URL de ejemplo y Order marcado en Eventos recomendados](./screenshots/config.jpg)

Para probarlo, tocá **Simular notificación**, elegí el evento, completá **Data ID** con el ID del recurso y tocá **Enviar**.

![Simulador de prueba con Order seleccionado, campo Data ID y botón Enviar](./screenshots/simular.jpg)

Revisá en la terminal que haya llegado el `POST` a `/api/mercadopago`.

## Comprobar la entrega

Después de un pago de prueba, abrí **Inicio → Webhooks** y seleccioná la notificación.

![Historial de Webhooks con fecha, estado HTTP, acción, evento e ID del recurso](./screenshots/historial.jpg)

**200 - Entregado** indica que tu aplicación recibió la notificación, no que el pago se aprobó.

![Detalle de una notificación de reembolso entregada con HTTP 200](./screenshots/detalle.jpg)

<details>
<summary>¿No aparece la notificación?</summary>

Revisá el entorno y el filtro de fechas.

![Historial vacío y selector de fechas de Notificaciones enviadas](./screenshots/sin-envios.jpg)

</details>

[Capturas del historial y del detalle: Mercado Pago](https://www.mercadopago.com.ar/developers/es/docs/checkout-pro-orders/notifications).

---

[Volver al inicio](../../README.md)