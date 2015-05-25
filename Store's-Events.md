`Fluxo.Store` and `Fluxo.CollectionStore` can emits and react on events, using the
`on` and `trigger` methods.

The `on` method accepts two arguments, the first is an array of events names
and the second is the callback.

To cancel the event subscription you can invoke the returned canceler on the
event subscription.

```javascript
// Registers the event
var eventCanceler = myStore.on(["change:name"], function () {
  alert("wow, you changed the name");
});

// Cancels the event
eventCanceler.call();
```

The `trigger` method accepts one argument, the array with the events names that
you want trigger. So every registered event on the events names will be triggered.

```javascript
myStore.trigger(["myCustomEvent", "change"]);
```

The CollectionStore and Store emits `change` and `change:<NAME-OF-ATTRIBUTE>` when
you set an attribute using `set` method.

The CollectionStore emits `change` when something change on the store or the children
stores, `change:stores` when something change on store, and `add` or `remove` when
you add or remove some store.