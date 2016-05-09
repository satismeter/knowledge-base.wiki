To install SatisMeter into your Shopify theme, add the following snippet to the line above the `</head>` tag on your main theme.liquid template file.

![Shopify](https://cloud.githubusercontent.com/assets/10656/15112464/af84e856-15ee-11e6-9cc3-44ff0a9c413b.png)

![Shopify code](https://cloud.githubusercontent.com/assets/10656/15112643/cc846b88-15ef-11e6-81c6-4d9a5414eb49.png)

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

You will need to replace YOUR_WRITE_KEY above with your actual Write key (you can find it in SatisMeter Settings / Integrations / API keys).