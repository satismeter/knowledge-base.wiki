You can send custom attributes to our API and see it next to each response on our dashboard or as an attribute using other services via integration. 

Here is a sample of code snippet that sends custom user attributes :

```javascript
satismeter({
  token: 'XXXXX',
  user: {
    id: '123'
  },
  attributes: {
    plan: 'Business',
    age: '34'

  }
});
```


Segment users can add custom attributes as traits like this:
 
```javascript
analytics.identify('007', {
 name: 'James Bond',
 attributes: {
   licence: 'to kill',
   drink: 'Vesper Martini'
 }
});
```