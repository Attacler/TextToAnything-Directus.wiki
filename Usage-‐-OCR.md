# Using OCR

## Interface
When adding a field, choose the OCR interface: <br>
![image](https://github.com/user-attachments/assets/41d92c1b-3360-4232-a440-3ef4db14f03d)

This enables two features on the page:
### Sidebar button <br>
![image](https://github.com/user-attachments/assets/a015a208-d1f2-43da-a0da-585a5e6bfba1)<br>
Click to upload a file from disk for OCR.
### Image button
Hover over an image to show the OCR button: <br>
![image](https://github.com/user-attachments/assets/e9f6cbab-403b-46f2-9486-a6bf5c9c24fd)
<br>
Clicking on a OCR button opens a draggable floating window: <br>
![image](https://github.com/user-attachments/assets/d971a515-5d2c-4781-9e29-868713f38d18) <br>
You can drag the window across the screen.
Click highlighted text to insert it into any input by simply clicking the input.

## Flows
For using OCR inside of flows you can use the following image: <br>
![image](https://github.com/user-attachments/assets/50279123-6c5f-4c1a-acfb-a2b16905cffc) <br>
This operation always works based on a Directus FileID.

## Programmatically
You can also use OCR within Directus Hooks/Endpoints/Operations.
This can be done trough globalThis.TTA.

### Based on a file
Example usage:
```ts
const result = await globalThis.TTA.OCRBasedOnAsset(
      fileID,
      language, // for example eng for english
      mode // can be text, horc or blocks
);
```

### Based on a buffer
Example usage:
```ts
const result = await globalThis.TTA.OCRbasedOnFileBuffer(
      buffer, // the buffer that contains the image
      fileName, // name of the file, for example test.png
      language, // for example eng for english
      mode // can be text, horc or blocks
);
```