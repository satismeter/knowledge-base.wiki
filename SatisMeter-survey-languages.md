By default SatisMeter shows surveys in a language you choose in SatisMeter settings. 
If you'd like to show survey in different language for each user, you can override this in the HTML snippet:

`satismeter({`
  `token: "XXXXX",`
  `user: {`
    `// ...`
  `},`
  `language: 'de'`
`});`

Segment users can use `user_locale` variable in standard [Java locale format](http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html) (e.g. "en_US", "nl_NL")