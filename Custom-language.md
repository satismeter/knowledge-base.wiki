You can set survey language on user basis.

Here is a sample of code snippet that sets language:

```javascript
satismeter({
  token: 'XXXXX',
  user: {
    id: '123'
  },
  language: 'fr'
});
```


Segment users can add traits like this:
 
```javascript
analytics.identify('007', {
  language: 'pt-br'
});
```