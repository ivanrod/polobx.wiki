With your `PolobxBehavior` you can bind your state to properties of your elements.

Use `statePath` field in your property to define the store and path you want to bind to it:

*my-view.html*
```html
<link rel="import" href="my-state.html">
<dom-module id="my-view">
  <template>
    ...
    <p>My element var: [[myVar]]</p>
    ...
  </template>
  <script>
    Polymer({
      is: 'my-view',
      behaviors: [PolobxBehavior],
      properties: {
        myVar: {
          type: String,
          statePath: {
            store: 'myStore',
            path: 'foo'
          }
        }
      }
    });
  </script>
</dom-module>
```