The post select component allows you to have a button (or clickable area) that opens a media-modal like UI for finding and selecting posts. It supports browsing, searching and filtering of posts shown. You can configure it to support different post types, and the number of posts it supports. You can also specify the order of the selected posts.

![image](https://user-images.githubusercontent.com/494927/35505702-d334667e-04de-11e8-8afc-4e21b1f83138.png)

**Usage**

There are 2 components you can use for this. 

* Simple button component. 
* Inspector control.

## Button Component Usage Instructions.

![image](https://user-images.githubusercontent.com/494927/35620116-ff991d00-0677-11e8-8824-2d5a46618184.png)

The components are available globally as `window.hm.components`  Its probably worth creating a reference to make this easier to use.

You can then use this component exactly as you would any other react component. 

```js
// ES6
const { PostSelectButton } = hm.components;
const { attributes, setAttributes } = props;

<PostSelectButton 
    value={ attributes.postIds }
    onSelect={ posts => setAttributes( { postIds: posts.map( p => p.id ) } ) }
    postType="page" 
    btnProps={ { isLarge: true } }
>
    { __( 'Button text' ) }
</PostSelectButton>

// ES5
var PostSelectButton = hm.components.PostSelectButton;

wp.element.createElement( PostSelectButton, {
    value: props.attributes.postIds,
    onSelect: function( posts ) { props.setAttributes( { postIds: _.map( posts, function( post ) {
        return post.id;
    } } ) }, 
    postType: 'page',
    btnProps: { isLarge: true }, 
}, __( 'Button Text' ) );
```

**Prop Types**
* **onSelect** Function. Required. Called when the 'select' button is clicked and posts are selected.
* **postType** String. Post type. Supports a single custom post types as long as they are configured to show in the REST API. 
* **btnProps** Object. Optional. Props passed to the Gutenberg core Button component. Refer to the documentation/code for that component for more info on what is supported. 
* **termFilters** Array. What taxonomy filters are supported in the browse view. If not provided, this defaults to all public taxonomies for this post type, so unless you need to change this, don't worry about seeting this property. Each item in the filters array needs the following data `{ slug: 'publisher', 'label': 'Publishers', rest: 'publisher' }`

**Notes**
* The onSelect callback receives full post objects. But the value prop expects ID's only. You may want to use the data available in the full post object to render a preview, but you probably don't want to store all this data - you only really need the post IDs. If you do this, you can use the Gutenberg component `withAPIData` to retrieve the full post data again.
* By default the button has no appearance. To make your button look like a button, you need to pass the `isLarge: true` to the `buttonProps` prop. The default setting (button has no appearance) is useful if you want to make an image or preview of your post clickable. 

## Post Select Sidebar Control

This component is just a wrapper around the button component intended for use in the block InspectorControls. This is the advanced block settings UI and appears in the sidebar. 

![image](https://user-images.githubusercontent.com/494927/35620147-1f5e53b2-0678-11e8-9bbf-664448995e5b.png)

Sidebar controls are also available globally, as `window.hm.controls`. Its probably worth creating a reference to keep your code simpler.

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