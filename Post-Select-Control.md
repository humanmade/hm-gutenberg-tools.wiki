This component is just a wrapper around the [post select button component](https://github.com/humanmade/hm-gutenberg-tools/wiki/Post-Select-Button) intended for use as a child of an `InspectorControls` component. This is the advanced block settings UI and appears in the sidebar. 

![image](https://user-images.githubusercontent.com/494927/35620147-1f5e53b2-0678-11e8-9bbf-664448995e5b.png)

All sidebar controls provided by hm-gutenberg-tools are also available globally, as `window.hm.controls`. Its probably worth creating a reference to keep your code simpler.

```js
// ES6
const { PostControl } = hm.controls;

<PostControl
    label={ __( 'Linked Page.' ) }
    value={ value }
    onChange={ value => setAttributes( value ) }
    btnText={ __( 'Select Page' ) }
    postSelectProps={ { postType: 'page' } }
/>

// ES5
var PostControl = hm.controls.PostControl;

wp.element.createElement( PostControl, {
    label: __( 'Linked Page.' ),
    value: value,
    onChange: function( value ) { setAttributes( { value: value } ) },
    btnText: __( 'Select Page' ),
    postSelectProps: { postType: 'page' },
} );
```

**Notes**
* **postSelectProps** are just the props passed to the post select button. Refer to the component docs for more info on what is supported. 