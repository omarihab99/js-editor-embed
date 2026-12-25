# js-editor-embed

A rich text, code and markdown editor for any site, with one script tag:

```html
<textarea name="body" data-js-editor="richtext"></textarea>
<script src="https://omarihab99.github.io/js-editor-embed/v1/embed.js"></script>
```

`data-js-editor` can be `richtext`, `code` or `markdown`. For code, set the language with `data-language`: `javascript`, `css`, `html`, `json` or `markdown`.

From JavaScript:

```js
const editor = JsEditorEmbed.create(document.querySelector('#editor'), { mode: 'markdown' });
editor.on('change', ({ value }) => console.log(value));
```

This repository only holds built files. They're published from the project's own repository.
