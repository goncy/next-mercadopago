# Cuentas de prueba

Las cuentas de prueba son importantes durante el periodo de desarrollo ya que como estamos manejando dinero, las interacciones de nuestra aplicación deberían ser entre cuentas de prueba con dinero ficticio.

## Índice

- [Crear cuentas de prueba](#crear-cuentas-de-prueba)
- [Tarjetas de prueba](#tarjetas-de-prueba)

## Crear cuentas de prueba

Podés hacerlo de dos formas: **a mano**, siguiendo los pasos de abajo, o **con el MCP de Mercado Pago**: [configurá el MCP](../mcp/README.md) y copiá este prompt en tu agente.

```text
Usando el MCP de Mercado Pago, asegurate de tener una cuenta de prueba vendedora y una compradora (creálas si no existen), cargale 10000 de saldo a la compradora y mostrame el usuario de cada una.
```

El MCP no muestra las contraseñas. Para consultarlas o crear una cuenta a mano, seguí estos pasos.

### A mano

Con tu cuenta principal, entrá a [Integraciones](https://www.mercadopago.com.ar/developers/panel/app) y elegí **Cuentas de prueba** en el menú izquierdo, antes de abrir una aplicación.

![Gestión de integraciones con Cuentas de prueba resaltado en el menú izquierdo](./screenshots/acceso.jpg)

Si ya estás dentro de una integración con Orders, también podés entrar desde **Inicio → Recursos → Cuentas de prueba** o **Credenciales → Cuenta de prueba → Administrar cuentas de prueba**.

Buscá una vendedora y una compradora del mismo país. Si ya aparecen `Seller Test User` y `Buyer Test User`, reutilizalas. Si falta alguna, tocá **Crear cuenta de prueba**.

En **Buyer Test User**, copiá **E-mail** para pagar como invitado. Si vas a iniciar sesión, usá **Usuario** y **Contraseña**. El **Código de verificación** está en la misma tarjeta.

![Cuentas de prueba con el e-mail de la compradora resaltado y los datos ocultos](./screenshots/cuentas.jpg)

Para crear una cuenta, indicá un país, un nombre, un tipo de cuenta (`Comprador`, `Vendedor` o `Marketplace`) y un monto inicial de crédito.

> [!NOTE]
> Podés tener hasta 15 cuentas de prueba y no se pueden borrar. Si llegaste al límite, reutilizá una: desde su menú (`⋮`) podés cambiarle el nombre y el tipo en `Editar datos`.

> [!TIP]
> Generalmente vas a necesitar al menos dos cuentas de prueba: una para el `Vendedor` y otra para el `Comprador`. En algunos casos, como el de `Marketplace`, vas a necesitar una tercer cuenta para representar al `Intermediario` que no es ni comprador ni vendedor.

![Formulario con país, nombre, tipo de cuenta y saldo inicial](./screenshots/form-cuenta.jpg)

Luego abrimos una ventana de incógnito (u otro perfil del navegador) y nos logueamos con la cuenta de prueba para asegurarnos de que la creamos correctamente. Si te pide un código por e-mail, usá el `Código de verificación` que aparece en la cuenta.

![Inicio de sesión con una cuenta de prueba](./screenshots/login-prueba.jpg)

Ahora ya podemos usar la cuenta de prueba para interactuar con nuestras aplicaciones.

## Tarjetas de prueba

Con el MCP, [configurado](../mcp/README.md), podés pedirle las tarjetas a tu agente:

```text
Usando el MCP de Mercado Pago, mostrame las tarjetas de prueba de mi país y qué nombre de titular y documento usar para que el pago sea aprobado, rechazado o quede pendiente.
```

### A mano

En una aplicación con Orders, elegí **Prueba → Inicio**. Buscá **Tarjeta de prueba** a la derecha o debajo de las pestañas. Cambiá **Marca** y **Estado del pago** y copiá los datos que muestra el panel, incluido el titular.

![Tarjeta de prueba con selectores de marca y estado del pago y titular APRO](./screenshots/tarjeta.jpg)

Si tu integración muestra **Tarjetas de prueba** en el menú, entrá ahí o consultá las [tarjetas por país](https://www.mercadopago.com.ar/developers/es/docs/your-integrations/test/cards). El nombre del titular define el resultado que querés simular:

| Titular | Resultado |
| --- | --- |
| `APRO` | Aprobado |
| `OTHE` | Rechazado |
| `CONT` | Pendiente |

Si pagás con tarjeta sin iniciar sesión (como invitado) y la vendedora es una cuenta de prueba, en `E-mail para comprobante` poné el e-mail de la cuenta compradora de prueba. Copialo desde **Cuentas de prueba → Buyer Test User → E-mail**. Con cualquier otro e-mail, Mercado Pago rechaza el pago con "Una de las partes con la que intentás hacer el pago es de prueba", porque la vendedora es de prueba y el comprador no.

> [!NOTE]
> Cuando el pago lleva una comisión de Marketplace (`marketplace_fee`), en nuestras pruebas pagar como invitado con una tarjeta de prueba fallaba con "No pudimos procesar tu pago". Iniciando sesión con la compradora de prueba y pagando con dinero disponible, el pago se aprueba.

Referencia: [Cuentas de prueba de Mercado Pago](https://www.mercadopago.com.ar/developers/es/docs/your-integrations/test/accounts).

---

[Volver al inicio](../../README.md)