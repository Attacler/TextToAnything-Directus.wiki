# Barcodes
## Flows
To generate a barcode you can use our operation:

<img src="https://github.com/Attacler/TextToAnything-Directus/assets/42644889/c4fd750d-542e-44ef-ad4b-c5e669aafea5" height="500px">

Any of the variables can be used in combination with the {{}} tags that Directus Flows supports by default.

## Programmatically
You can also generate barcodes within Directus Hooks/Endpoints/Operations.
This can be done trough globalThis.TTA.

An example usage:
```ts
const fileID = await globalThis.TTA.generateBarCode({
    "barcodeContent": "Your barcode content!",
    "barcodeType": "code128",
    "scale": 2,
    "height": 10,
    "includetext": true,
});
```