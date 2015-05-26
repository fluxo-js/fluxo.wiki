Store and StoreCollection support mixins, the usage is identical to React mixins.

```javascript
var Helloable = {
  sayHello: function () {
    alert("Hello");
  }
};

var Person = Fluxo.Store.extend({
  mixins: [Helloable]
});

var samuel = new Person();

samuel.sayHello(); // => alert the "Hello" string
```