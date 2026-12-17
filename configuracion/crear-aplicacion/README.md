# Crear aplicación de Mercado Pago

En este documento vamos a ver como crear una aplicación en Mercado Pago para luego usar en nuestra aplicación Next.js. Cada aplicación de Mercado Pago tiene un conjunto de credenciales, configuraciones y nos permite configurar notificaciones de eventos relacionados con transacciones.

Podés hacerlo de dos formas: **a mano**, siguiendo los pasos de abajo, o **con el MCP de Mercado Pago**: [configurá el MCP](../mcp/README.md) y copiá este prompt en tu agente.

```text
Usando el MCP de Mercado Pago, creá una aplicación para pagos online en una integración propia. Producto: <Checkout Pro | Checkout Bricks | Suscripciones | Checkout API>. Nombre: <tu usuario>-next-mercadopago. Mostrame el resumen antes de crearla.
```

## A mano

Entrá a [Integraciones](https://www.mercadopago.com.ar/developers/panel/app) y tocá **Crear aplicación** arriba a la derecha. Si ya tenés una para el producto que querés probar, abrila con la flecha de su fila.

![Gestión de integraciones: Crear aplicación y lista de aplicaciones existentes](./screenshots/crear-aplicacion.jpg)

Para seguir a mano, elegí **Crear en el panel de integración**. Si es tu primera aplicación, puede que veas directamente esta pantalla.

![Opciones de creación: elegí la segunda, Crear en el panel de integración](./screenshots/crear-opciones.jpg)

En **Elegí una solución para integrar**, seleccioná el producto del ejemplo. Si te pide el **Tipo de API**, elegí según el código que vas a ejecutar:

![Soluciones: Checkout Pro, Checkout API con Bricks y Suscripciones](./screenshots/soluciones.jpg)

| Ejemplo | Solución | API |
| --- | --- | --- |
| Checkout Pro y Marketplace | Checkout Pro | Orders |
| Checkout API y Checkout Bricks | Checkout API | Payments |
| Suscripciones | Suscripciones | No aplica |

<details>
<summary>¿Estás siguiendo Checkout API o Bricks?</summary>

En **Otros datos → Tipo de API**, cambiá **API de Orders** (la opción inicial) por **API de Payments**. Los ejemplos de este repositorio usan Payments.

![Selector de API con Payments resaltado](./screenshots/payments.jpg)

</details>

En **Otros datos**, revisá el nombre sugerido o escribí uno propio, aceptá los términos y tocá **Crear aplicación**.

![Formulario de Checkout Pro con API de Orders, nombre y aceptación de términos](./screenshots/app-form.jpg)

## Cómo orientarte en el panel

Si Mercado Pago te pide validar tu identidad, escaneá el QR desde la app. Si aparece **Conocé el Panel del desarrollador**, podés elegir **Empezar** para recorrerlo o **Saltar** para ir a la integración.

En **Inicio**, elegí **Prueba**. En las aplicaciones con Orders, las [credenciales](../credenciales/README.md) y la [tarjeta de prueba](../cuentas-de-prueba/README.md#tarjetas-de-prueba) aparecen a la derecha o debajo de las pestañas, según el ancho de la ventana.

Para [configurar las notificaciones](../webhook/README.md), usá **Configuración de webhooks** en el menú izquierdo. La pestaña **Webhooks** del centro muestra los envíos.

![Configuración de webhooks en el menú lateral y Webhooks en las pestañas de Inicio](./screenshots/inicio.jpg)

Más sobre el [panel](https://www.mercadopago.com.ar/developers/es/docs/your-integrations/dashboard) y de [Inicio](https://www.mercadopago.com.ar/developers/es/docs/your-integrations/application-details) de Mercado Pago.

---

[Volver al inicio](../../README.md)
