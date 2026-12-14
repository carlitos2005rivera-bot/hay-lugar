# Fuego Costero — Menú en línea

Página sencilla con el menú para que los clientes lo vean en su celular escaneando un código QR.

- **Menú:** https://carlitos2005rivera-bot.github.io/hay-lugar/fuego-costero/
- **Cartel con el QR para imprimir:** `cartel-qr.png` (o abre `cartel.html` y presiona Imprimir, tamaño carta)

## Cambiar precios o platillos

Abre `index.html`, busca el platillo y cambia el texto. Cada platillo es una línea así:

```html
<li class="platillo"><span class="nombre">Al Ajo</span><span class="puntos"></span><span class="precio">$220</span></li>
```

Para agregar uno, copia una línea completa y cambia el nombre y el precio. Al subir el cambio a GitHub la página se actualiza sola en uno o dos minutos. **El QR no cambia**: sigue llevando a la misma dirección, no hay que reimprimirlo.

## Archivos

```
index.html         El menú
cartel.html        Cartel para imprimir con el QR
cartel-qr.png      El mismo cartel como imagen (para imprimir o mandar por WhatsApp)
qr-menu.svg        Solo el código QR
vista-previa.png   Imagen que aparece al compartir el enlace por WhatsApp o Facebook
fuentes/           Letra Oswald (licencia libre SIL OFL)
```
