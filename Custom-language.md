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
|Chinese|zh|
|Czech|cs|
|Danish|da|
|Dutch|nl|
|English|en|
|German|de|
|French|fr|
|Indonesian|id|
|Italian|it|
|Latvian|lv|
|Norwegian|no|
|Persian|fa|
|Polish|pl|
|Portuguese|pt|
|Brazilian Portuguese|pt-br|
|Russian|ru|
|Slovak|sk|
|Spanish|es|
|Swedish|sv|
|Turkish|tr|

# Language auto-detection

Alternatively, we can auto-detect language based on browser settings. Please get in touch with us at support@satismeter.com for setting up automatic language detection.