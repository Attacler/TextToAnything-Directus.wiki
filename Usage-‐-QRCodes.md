# QRCodes

## Flows
To generate a QRcode you can use our operation:

<img src="https://github.com/Attacler/TextToAnything-Directus/assets/42644889/eaa44248-1c8b-4171-ab1d-f82c2cc74e17" height="500px">

Any of the variables can be used in combination with the {{}} tags that Directus Flows supports by default.
Light color is being used for the background color. The dark color is for the for the foreground.

## Programmatically
You can also generate QRCodes within Directus Hooks/Endpoints/Operations.
This can be done trough globalThis.TTA.

An example usage:
```ts
const fileID = await globalThis.TTA.generateQRCode({
    "content": "Your barcode content!",
    "darkColor": "fff",
    "lightColor": "000",
    "margin": 2,
    "width": 200
});
```
