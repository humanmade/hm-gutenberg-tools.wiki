**DEPRECATED** This component is now deprecated. You can use the core `wp.editor.RichText` component and set the `format` prop to `string`. This component is now just a wrapper around this. 

The core Gutenberg Editable component is great, but it doesn't allow you to store your attribute data as a string. However you might need to do this if you're rendering your block in PHP.

This block is a wrapper for the core Gutenberg editable component, that accepts a value as a string (that contains HTML) instead of an array (of react components). It will handle converting your value into a format the Editable component can work with. 

## Usage

```js
// ES6
var EditableHTML = hm.components.EditableHTML;
var { attributes, setAttributes } = props;

<EditableHTML
    value={ attributes.textString }
    onChange={ textString => setAttributes( { textString } }
    multiline="p"
    placeholder={ __( Editable HTML field ) }
/>

// ES5
var EditableHTML = hm.components.EditableHTML;
var attributes = props.attributes;
var setAttributes = props.setAttributes;

wp.element.createElement( EditableHTML, {
    value: attributes.textString,
    onChange: function( textString ) { setAttributes( { textString: textString } ) },
    multiline: 'p',
    placeholder: 'Editable HTML field',
} );
```

### Prop Types

This supports exactly the same props as the core Gutenberg Editable component. Refer to the documentation for this component for more information.  
## Caveats

* Multi-line editable components take children of a single type. e.g. paragraphs. You specify the child element when configuring the component. If you use the EditableHTML component, and for some reason  the stored data does not only include allowed child elements e.g. You migrated this data or someone edited the stored JSON, and now the stored data has an image in it. In this case the block may break and some data loss could occur.