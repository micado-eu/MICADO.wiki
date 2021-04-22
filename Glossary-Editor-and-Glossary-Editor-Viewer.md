# Editor component guide

This document shows how to use the glossary editor components that allows to write descriptions which
will have glossary references.  
This document describes how to use the frontend components.
## Frontend components
### GlossaryEditor.vue
This component can be found in the PA and CSO apps, and it is used to show an editable field with a
menu bar for styles.
It can be imported and used like in this example:
Vue script:  
```js
components: {
    'glossary-editor': require('components/GlossaryEditor.vue').default
},
```  
Vue template:  
```html
<glossary-editor
    class="desc-editor q-mb-xl"
    v-model="internalDescription"
    readonly
    :maxCharLimit="description_max_length"
    ref="editor"
/>
```
Props:
- value (v-model): Markdown or HTML string with the editor content (see isContentHTML prop).
- readonly: Sets the editor to read only mode. Defaults to false.
- isContentHTML: Set this prop to true if the content passed in v-model is an HTML string. Defaults to false
- maxCharLimit: Maximum number of characters allowed before showing and error. Null value means that there is no limit. Defaults to null.
  
Using a ref, we can use the reference to call the editor methods. Available methods are:
- async getContent(): Returns the content of the editor in Markdown if the isContentHTML prop is false,
else returns HTML.
- async getMarkdown(): Returns the content of the editor in Markdown.
- getHTML(): Returns the content of the editor in HTML.
- setContent(content, isHTML = false): Sets the content of the editor passed as argument. The
argument can be Markdown or HTML, depending on the isHTML argument. For example, you can get the content using:
this.$refs.editor.getContent()
- hasError(): Returns true if there is an error (at the moment only if there are more characters than the max character limit allows).  
The editor is customizable using css.
### GlossaryEditorViewer.vue
This component can be found in all apps, and it is used to show the descriptions saved using the editor. It
also allows to display the tooltips for the glossary elements found in the description.
References to the glossary will be shown underlined and hovering over them with the mouse will show
the tooltip.
In can be imported and used like in this example:
Vue script:
```js
components: {
    'glossary-editorviewer': require('components/GlossaryEditorViewer.vue').default
},
```
Vue template:
```html
<glossary-editor-viewer
    class="viewer"
    :content="item.description"
    glossary_fetched
    :lang="lang"
    readMore
    @readMorePressed="doSomething"
    @readLessPressed="doSomethingElse"
>
    <template v-slot:append>
        <span>Some content</span>
    </template>
</glossary-editor-viewer>
```
Props:
- content: Markdown or HTML string with the editor content (see isContentHTML prop).
- glossary_fetched: Marks if the glossary has already been fetched. If false, the
GlossaryEditorViewer will fetch the glossary to look for references. If showing this component
multiple times in a page, it is recommended to fetch the glossary manually and setting this prop to
true, so that the fetching is only done one time. Defaults to false.
- lang: Language of the glossary references. This will be usually the language of the page. Defaults
to “en”.
- isContentHTML: Set this prop to true if the content passed in the content prop is an HTML string.
Defaults to false.
- readMore: If set, the content will be truncated to 300 characters and a read more button will be displayed. When pressed, the full content will be shown. Defaults to false.  
It emits the following events:
- readMorePressed: Emitted when the read more button is pressed (button only shown if readMore is set)
- readLessPressed: Emitted when the read less button is pressed (button only shown if readMore is set)  
It has the followings slots available:
- Append: Inserts the content after the text (between the text and the read more/less button if readMore is set)
The editor viewer is customizable using css.
### Mixin markdownConverterMixin.js
Both components are based around the markdownConverterMixin mixin. There should not be a need to
directly use this mixin, but in case it is needed, this mixin has 3 methods available:
- HTMLToMarkdown(html): Converts an HTML string to Markdown.
- markdownToHTML(markdown): Converts a Markdown string to HTML.
- markGlossaryReferences(html, lang): Given an HTML string and the language of the glossary
references, marks the glossary references with the correct HTML tags. Returns a promise with the
resulting string.