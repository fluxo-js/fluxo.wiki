Fluxo.Store and Fluxo.CollectionStore can emits and react on events, using the
`on`, `triggerEvent` and `triggerEvents` methods.

The `on` method accepts two arguments, the first is an array of events names
and the second is the callback.

To cancel the event subscription you can invoke the returned canceler on the
event subscription.

```javascript
// Registers the event
var eventCanceler = myStore.on(["change:name"], function (store) {
  alert("wow, you changed the name");
});

// Cancels the event
eventCanceler.call();
```

The `triggerEvents` method accepts one argument, the array with the events names that
you want trigger. So every registered event on the events names will be triggered. If
you want trigger only one event use the `triggerEvent`.

```javascript
myStore.triggerEvents(["myCustomEvent", "change"], "myCustomArgument");
```

The CollectionStore and Store emits `change` and `change:<NAME-OF-ATTRIBUTE>` when
you set an attribute using `set` or `setAttribute` methods.

The CollectionStore propagates all the children event's stores with the prefix `stores:`, so, with you
trigger an event like "sayHello" on a store of a collection, the CollectionStore will trigger the `stores:sayHello` event.

Attention: the `change` event on CollectionStore isn't triggered  when its children stores change, this kind of event is triggered on `stores:change` name.

##Wildcard event

Every triggered event on the CollectionStore and Store emits a wildcard event.

Example: if you trigger the event "sayHello" on your store, the event called "*" will
be triggered, but the arguments to the callback for this event is diferrent of other 
events. The first argument will be the name of event that was triggered before, the rest
is the same of other events.

```js
myStore.on(["sayHello"], function (store) {
  //...
});

myStore.on(["*"], function (eventName, store) {
  // triggering the  "sayHello" event will trigger this event with the 
  // argument "eventName" with the value "sayHello".
});

myStore.triggerEvent("sayHello");
```