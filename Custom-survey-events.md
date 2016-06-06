SatisMeter’s survey for web supports the following javascript events:
- display - survey was displayed
- dismiss - survey was dismissed without leaving feedback
- submit - survey was completed

These events can be used on the client-side for use-cases like opening a chat window upon leaving certain feedback.

## Example

```js
satismeter({
  token: "XXXXXXXXXX",
  user: {
    id: "1234",
    ...
  },
  events: {
    display: function() {
      console.log('survey displayed');
    },    
    submit: function(response) {
      console.log('survey submitted');
    },
    dismiss: function() {
      console.log('survey dismissed');
    }
  }
});
```