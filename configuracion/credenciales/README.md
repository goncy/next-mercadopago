# Credenciales

Abrí tu aplicación en [Integraciones](https://www.mercadopago.com.ar/developers/panel/app).

## A mano

En **Credenciales**, elegí **Prueba** y copiá las claves que pide tu `.env.example`. Si no ves el selector, entrá en **Credenciales de prueba**.

![Credenciales de prueba con los botones para copiar Public Key y Access Token](./screenshots/acceso.jpg)

Si creaste la aplicación con la cuenta vendedora de prueba, usá las credenciales de producción de esa cuenta.

## Con el MCP de Mercado Pago

En vez de copiarlas a mano, [configurá el MCP](../mcp/README.md) y copiá este prompt en tu agente. El agente las escribe directamente en tu `.env.local`:

```text
Usando el MCP de Mercado Pago, traé las credenciales de mi aplicación (si tengo más de una, preguntame cuál usar). Copiá .env.example a .env.local y completá MP_ACCESS_TOKEN, NEXT_PUBLIC_MP_PUBLIC_KEY, NEXT_PUBLIC_MP_CLIENT_ID y MP_CLIENT_SECRET (solo las que estén en el archivo) con las credenciales de prueba. No me muestres las credenciales en el chat y no agregues el archivo a git.
```

---

[Volver al inicio](../../README.md)