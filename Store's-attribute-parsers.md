`Fluxo.ObjectStore` and `Fluxo.CollectionStore` have a feature called attribute parsers which you can use to enforce casting or parsing on received attributes:

``` javascript
Person = Fluxo.ObjectStore.extend({
  attributeParsers: {
    age: function (age) {
      return parseInt(age);
    }
  }
});
```