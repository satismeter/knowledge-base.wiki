### Anonymous survey

Use this feature for websites where you don't know the identity of your users. Without it enabled we survey only users that have a userId assigned.

_We support anonymous surveys in beta. Write to [our support](mailto:support@satismeter.com) to have it enabled on your account - then you can turn this feature on in your targeting settings._


After turning this feature on you can leave out the user identifying part of the code when installing SatisMeter on your web. 
The HTML code will look like this:

```javascript
<script>

(function() { window.satismeter = window.satismeter || function() {(window.satismeter.q = window.satismeter.q || []).push(arguments);};window.satismeter.l = 1 * new Date();var script = document.createElement("script");var parent = document.getElementsByTagName("script")[0].parentNode;script.async = 1;script.src = "https://app.satismeter.com/satismeter.js";parent.appendChild(script);})();


satismeter({
  writeKey: "XXXXX"
});
</script>
```


Segment users installing SatisMeter via Segment need to call the Identify function in their Segment code, see [here](https://segment.com/docs/libraries/analytics.js/#identify). 

Segment automatically assigns an anonymous ID to users, so you can leave the userId and other traits empty, just include this inside your Segment code: 
```javascript

analytics.identify();  

```

