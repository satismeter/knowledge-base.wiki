![Shopify with SatisMeter widget](https://cloud.githubusercontent.com/assets/12846380/15139934/063d265e-1699-11e6-98b4-9b0cdee17eb4.png)

To install SatisMeter into the Shopify Thank You page, head to your Settings > Checkout page: http://myshopify.com/admin/settings/checkout

![Shopify checkout page](https://cloud.githubusercontent.com/assets/12846380/15140105/f8006898-1699-11e6-8b05-64eff1d113d8.png)

Scroll down to the “Additional content scripts” field as shown above, and paste the following code :
```html
{% if customer %}
<script>
(function() { window.satismeter = window.satismeter || function() {(window.satismeter.q = window.satismeter.q || []).push(arguments);};window.satismeter.l = 1 * new Date();var script = document.createElement("script");var parent = document.getElementsByTagName("script")[0].parentNode;script.async = 1;script.src = "https://app.satismeter.com/satismeter.js";parent.appendChild(script);})();

satismeter({
  writeKey: "YOUR_WRITE_KEY",
  user: {
    id: "{{customer.id}}",
    name: "{{customer.name}}",
    email: "{{customer.email}}"
  }
});
</script>
{% endif %}
```
You need to replace YOUR_WRITE_KEY above with your actual Write key (you can find it in SatisMeter Settings / Integrations / API keys).

To show SatisMeter pop-up on the right-hand side, go to SatisMeter Settings / Customize Survey / Position on Screen, and change the value from "Footer" to "Bottom Right", as seen below:
![SatisMeter Position on Screen](https://cloud.githubusercontent.com/assets/12846380/15140249/87a2ec28-169a-11e6-9ad9-62bfaa9487ed.png)