### Anonymous surveys

Use this feature for websites where you don't know the identity of your users. Without it enabled we survey only users that have userId assigned.

_We support for anonymous surveys in beta. Write [our support](mailto:support@satismeter.com) to have it enabled on your account - then you can turn this feature on in your targeting settings._


After turning this feature on you can leave out user identifying part of the code when installing SatisMeter into your web. 
The HTML code will look like this:

```javascript
<script>

(function() { window.satismeter = window.satismeter || function() {(window.satismeter.q = window.satismeter.q || []).push(arguments);};window.satismeter.l = 1 * new Date();var script = document.createElement("script");var parent = document.getElementsByTagName("script")[0].parentNode;script.async = 1;script.src = "https://app.satismeter.com/satismeter.js";parent.appendChild(script);})();


satismeter({
  token: "XXXXX"
});
</script>
```

Other options are using the IP address as user identifier. This way we make sure that we don't repeatedly show survey to user as long as he stays on the same IP address.

The HTML snippet would look like this:

```javascript
satismeter({
token: "XXXXX",
user: {
id: "88.100.78.186"
}
});
```
Segment users installing SatisMeter via Segment do not need this, Segment automatically assigns an [anonymous ID](https://segment.com/docs/libraries/analytics.js/#identify) to users so assigning alias ID yourself should not be necessary.