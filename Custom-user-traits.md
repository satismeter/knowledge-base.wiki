You can send user traits to our API and see it next to each response on our dashboard.

Here is a sample of code snippet that sends custom user traits:

```javascript
satismeter({
  token: 'XXXXX',
  user: {
    id: '123',
    traits: {
      plan: 'Business',
      age: '34'
    }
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