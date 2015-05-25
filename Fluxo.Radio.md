Internally Fluxo uses it own pub/sub implementation, this is a 20 LOC implementation.
Feel free to use on your app. The usage is very simple.

```javascript
// Create the event and store the "canceler" on a variable
var cancel = Fluxo.Radio.subscribe("alertMessage", function(message) {
  alert(message);
});

// Call the event
Fluxo.Radio.publish("alertMessage", "Hello!");

// Cancel the event
cancel();
```