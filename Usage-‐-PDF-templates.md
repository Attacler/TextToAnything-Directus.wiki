# PDF templates
When opening the TTA module you will see the following:
![image](https://github.com/Attacler/TextToAnything-Directus/assets/42644889/b7dba772-d921-4a50-a4be-d39a6a46d3e4)
Here you can see all templates and you can create new ones.

## Creating a template
On the top right you can click on the add button.

<img src="https://github.com/Attacler/TextToAnything-Directus/assets/42644889/81ec4750-4b71-43e3-ada4-fb7824a6c177" height="300px">

Here you can fill in a form to create a new template.

After this you can click on a template and it will open up the editor:
![image](https://github.com/Attacler/TextToAnything-Directus/assets/42644889/89540480-56d9-4cf1-af7b-1ce333cd9b94)The toolbar has the following actions (from left to right):
* Edit template properties, edit the format/name ect here
* Align your code (using [html-format](https://www.npmjs.com/package/html-format))
* Save, save the template
* Resizer, resizes the editor + preview window
* Close, close the template editor

The editor on the left allows you to use HTML to style your PDF. The dropdown allows you to switch between Header/Body/Footer. The header/footer will be repeated for every page.

It also allows you to use [LiquidJS](https://liquidjs.com/index.html) for any conditions/loops ect.

### Header/Footer
The header and footer have support for the following tags:
* **date** formatted print date
* **title** document title
* **pageNumber** current page number
* **totalPages** total pages in the document
And can be used with <span class="tagname"/>.

Example:
`<span class="pageNumber"/>/<span class="totalPages"/>`.

Keep in mind that there is no support for rendering images from an url right now.

You can embed images by using the Base64 format, you can use tools like [Base64 Guru](https://base64.guru/converter/encode/image) to convert your image into Base64.

## Using the template

### Flows
You can use the template in Flows with the TTA operation:

<img src="https://github.com/Attacler/TextToAnything-Directus/assets/42644889/76d15312-8219-404a-9f70-d38cb4f192ee" height="500px">

The fields are self describing and allow for the flow tags {{}} to be used for any variables.

### Programmatically
You can also generate PDF`s based on templates within Directus Hooks/Endpoints/Operations.
This can be done trough globalThis.TTA.

An example usage:
```ts
const fileID = await globalThis.TTA.generatePDFFromTemplate({
  template: templateIDHere,
  templatevariables: { variableOne: "A", variableTwo: "B"}
});
```