SatisMeter survey for web support the following javascript events:
- display - survey was displayed
- dismiss - survey was dismissed without leaving the feedback
- submit - survey was completed

These events can be used on client-side for use-cases like opening chat window upon leaving certain feedback.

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
