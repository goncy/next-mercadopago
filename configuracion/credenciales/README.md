# Credenciales

Abrí tu aplicación en [Integraciones](https://www.mercadopago.com.ar/developers/panel/app). Antes de copiar una clave, fijate en el **entorno**, no solo en el prefijo: en Checkout Pro con Orders las credenciales de prueba también empiezan con `APP_USR-`.

## A mano

En el menú izquierdo, entrá en **Credenciales** y elegí **Prueba** arriba. Si el producto no muestra el selector, entrá directamente en **Credenciales de prueba**. Usá el ícono de copiar junto a cada valor, sin revelar el Access Token.

![Credenciales de prueba con los botones para copiar Public Key y Access Token](./screenshots/acceso.jpg)

Si necesitás el usuario asociado, bajá hasta **Cuenta de prueba**. Para ver también a la compradora, tocá **Administrar cuentas de prueba**.

![Acceso a Administrar cuentas de prueba debajo de las credenciales](./screenshots/cuenta.jpg)

Copiá3. Copiá `.env.example` a `.env.local` en la carpeta de tu integración. Completá solo las variables que figuren en ese archivo.

| En Mercado Pago | En Next.js | Dónde se usa |
| --- | --- | --- |
| Access Token | `MP_ACCESS_TOKEN` | Solo en el servidor |
| Public Key | `NEXT_PUBLIC_MP_PUBLIC_KEY` | En el navegador |
| Client ID | `NEXT_PUBLIC_MP_CLIENT_ID` | Autorización de Marketplace |
| Client Secret | `MP_CLIENT_SECRET` | Solo en el servidor |

No subas `.env.local` a Git. Si Next.js ya estaba corriendo, reinicialo después de cambiar las variables.

### ¿Qué cuenta uso?

- **Checkout Pro con Orders:** desde tu cuenta principal usá **Prueba** para copiar las claves y [configurar el webhook](../webhook/README.md). En **Credenciales → Cuenta de prueba** podés consultar la cuenta asociada. Si seguís los prompts del MCP, la aplicación de la vendedora aparece como `TestApp-…` (ver [Las dos cuentas](../mcp/README.md#las-dos-cuentas)).
- **Checkout API y Bricks con Payments:** usá las credenciales de prueba de tu aplicación (`TEST-`).
- **Marketplace y Suscripciones a mano:** si creaste la aplicación con la cuenta vendedora **de prueba**, usá las credenciales de producción de esa aplicación. El dinero sigue siendo ficticio porque la cuenta es de prueba.

Referencia: [Credenciales de Mercado Pago](https://www.mercadopago.com.ar/developers/es/docs/your-integrations/credentials).

## Con el MCP de Mercado Pago

En vez de copiarlas a mano, [configurá el MCP](../mcp/README.md) y copiá este prompt en tu agente. El agente las escribe directamente en tu `.env.local`:

```text
Usando el MCP de Mercado Pago, traé las credenciales de mi aplicación (si tengo más de una, preguntame cuál usar). Copiá .env.example a .env.local y completá MP_ACCESS_TOKEN, NEXT_PUBLIC_MP_PUBLIC_KEY, NEXT_PUBLIC_MP_CLIENT_ID y MP_CLIENT_SECRET (solo las que estén en el archivo) con las credenciales de prueba. No me muestres las credenciales en el chat y no agregues el archivo a git.
```

---

[Volver al inicio](../../README.md)