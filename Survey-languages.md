By default SatisMeter shows surveys in a language you choose in SatisMeter settings. 
If you'd like to show survey in different language for each user, you can override this in the HTML snippet:

```javascript
satismeter({
  writeKey: "XXXXXX",
  userId: ".....",
  traits: {.....},
  language: 'de'
});
```


You can also use  standard [Java locale format] for `language`.(http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html) (e.g. "en_US", "nl_NL").