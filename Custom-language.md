You can set survey language on per-user basis.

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


Segment users can set language like this:
 
```javascript
analytics.identify('007', {
  language: 'pt-br'
});
```

# Supported Languages

|Language|Code|
|--------|----|
|Czech|cs|
|Danish|da|
|Dutch|nl|
|English|en|
|German|de|
|French|fr|
|Italian|it|
|Polish|pl|
|Portuguese|pt|
|Brazilian Portuguese|pt-br|
|Russian|ru|
|Slovak|sk|
|Spanish|es|
|Swedish|sv|
|Turkish|tr|
