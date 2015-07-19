Fluxo.Store and Fluxo.CollectionStore can emits and react on events, using the
`on`, `triggerEvent` and `triggerEvents` methods.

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
myStore.triggerEvents(["myCustomEvent", "change"]);
```

The CollectionStore and Store emits `change` and `change:<NAME-OF-ATTRIBUTE>` when
you set an attribute using `set` method.

The CollectionStore propagates all the children event's stores with the prefix `stores:`, so, with you
trigger an event like "sayHello" on a store of a collection, the CollectionStore will trigger the `stores:sayHello` event.