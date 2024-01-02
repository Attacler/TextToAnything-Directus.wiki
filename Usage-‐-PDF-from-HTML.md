# PDF from HTML
## Flows
For generating a PDF, you can choose to use HTML. This can be done with the TTA generate PDF operation:

<img src="https://github.com/Attacler/TextToAnything-Directus/assets/42644889/0186a4d3-1fb1-4f86-84f5-ba1327c22bc0" height="400px">

## Programmatically
You can also generate PDF`s based on HTML within Directus Hooks/Endpoints/Operations.
This can be done trough globalThis.TTA.

An example usage:
```ts
const fileID = await globalThis.TTA.generatePDF({
    "pdfoptions": {
        "html": "<h1>Hello {{name}}!</h1>",
        "format": "A4",
       "landscape": false,
       "margin": 10,
       "marginRight": 5,
       "marginLeft": 500,
    },
    "filename": "file.pdf"
});
```