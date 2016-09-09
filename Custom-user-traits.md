You can send user traits to our API, see it next to each response on our dashboard and filter based on the values.

Here is a sample of code snippet that sends custom user traits:

```javascript
satismeter({
  writeKey: 'XXXXX',
  userId: '123',
  traits: {
    name: 'Bill Gates',
    plan: 'Business',
    age: '60'
  }
});
```


Segment users can add traits like this:
 
```javascript
analytics.identify('007', {
 name: 'James Bond',
 licence: 'to kill',
 drink: 'Vesper Martini'
});
```