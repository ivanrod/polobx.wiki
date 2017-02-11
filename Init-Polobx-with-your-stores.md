Create the behavior (with your stores & actions) to have access to the bindings:

*my-state.html*
```html
<link rel="import" href="../bower_components/polobx/polobx.html">

<script type="text/javascript">
var myStore = {
  store: {
    foo: 'bar'
  },

  actions: {
    changeFoo: function(newFoo) {
      this.store.foo = newFoo;
    }
  }
};

var myOtherStore = {
  store: {
    counter: 0
  },
  actions: {
    addOne: function() {
      this.store.counter++;
    }
  }
};

window.PolobxBehavior = createPolobxBehavior(
  {
    myStore: myStore,
    myOtherStore: myOtherStore
  }
);
</script>

```
