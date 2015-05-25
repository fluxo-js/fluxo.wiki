###Computed Properties

Store and CollectionStores has computed properties like Ember.js. Computed
properties let you declare functions that are properties that are computed in
certain events of your store. Look the example below:

```javascript
var Person = Fluxo.Store.extend({
  computed: {
    fullName: ["change:firstName", "change:lastName"]
  },

  fullName: function () {
    return (this.data.firstName + " " + this.data.lastName);
  }
});

var samuel = new Person({
  firstName: "Samuel",
  lastName:  "Simões"
});

samuel.data.fullName; // => "Samuel Simões"
```

Or a more complex example on a CollectionStore:

```javascript
var Todos = Fluxo.CollectionStore.extend({
  computed: {
    doneCount: ["change"]
  },

  doneCount: function() {
    var count; // compute the done todos count...
    return count;
  }
});

var myTodos = new Todos([{ done: true }]);

myTodos.data.doneCount; // => 1
```