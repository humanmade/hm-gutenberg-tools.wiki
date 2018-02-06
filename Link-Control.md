These control components are intended for use in the advanced block settings UI that appears in the sidebar. That means they should be children of the `InspectorControls` component.

![image](https://user-images.githubusercontent.com/494927/35820246-f0eff052-0a9c-11e8-9bca-c4e00bc18e50.png)

The link control is just a wrapper for the core Gutenberg URL input component. The only difference is the visual appearance and API is more aligned with other sidebar controls such as the [`TextControl`](https://github.com/WordPress/gutenberg/blob/20d0a13add9aee46bc1915b03d0e83221bbaa737/blocks/inspector-controls/text-control/index.js).

## Usage

```js
// ES6
const { InspectorControls } = wp.blocks;
const { LinkControl } = hm.controls;
const { attributes, setAttributes } = props;

<InspectorControls>
    <LinkControl
        label="Link"
        help="Some description text"
        value={ attributes.link }
        onChange={ link => setAttributes( { link } ) }
    />
</InspectorControls>

// ES5
var LinkControl = hm.controls.LinkControl;

wp.element.createElement( wp.blocks.InspectorControls, {}, [
    wp.element.createElement( LinkControl, {
        label: 'Link',
        help: 'Some description text',
        value: attributes.link,
        onChange: function( newValue ) { setAttributes( { link: newValue } ) },
    } ),
] );
```