By default SatisMeter shows surveys in a language you choose in SatisMeter settings. 
To show survey in different language for each user, override the language like this:

HTML snippet:

```javascript
satismeter({
  writeKey: "XXXXXX",
  userId: ".....",
  traits: {.....},
  language: 'de'
});
```


Segment users:
 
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
|Greek|el|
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

You can also use standard [Java locale format] for `language`.(http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html) (e.g. "en_US", "nl_NL").


# Language auto-detection

Alternatively, we can auto-detect language based on browser settings. Please get in touch with us at support@satismeter.com for setting up automatic language detection.