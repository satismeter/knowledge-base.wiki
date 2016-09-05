#FAQ: The first survey pops up right after a user signs up

The first survey is shown based on the setting of Settings/Targeting/ First survey after sign-up.

![Targeting](https://cloud.githubusercontent.com/assets/12846380/17769670/f83c1c28-6539-11e6-81bd-b8c0d07187ed.png)

If the first survey shows right after your user signs up, you probably didn’t send us the user's sign-up date. To do this, include a `createdAt` trait in the installation code of SatisMeter.

## Segment.com installation

When installing SatisMeter via Segment, you need to pass the `createdAt` trait inside the Identify call like this:

````
analytics.identify('007', {
 name: 'James Bond’,
 email: ‘007@sis.gov.uk’,
 createdAt: ‘2015-06-16T09:19:47.155Z’
});
````

For more info please have a look at [Segment documentation](https://segment.com/docs/integrations/satismeter/)

## HTML snippet installation

When installing SatisMeter via HTML snippet, you need to pass us the `createdAt` trait inside the code:

````
<script>
(function() { window.satismeter = window.satismeter || function() {(window.satismeter.q = window.satismeter.q || []).push(arguments);};window.satismeter.l = 1 * new Date();var script = document.createElement("script");var parent = document.getElementsByTagName("script")[0].parentNode;script.async = 1;script.src = "https://app.satismeter.com/satismeter.js";parent.appendChild(script);})();

satismeter({
  writeKey: "XXXXXXX",
  userId: "1234",
  traits: {
    name: "John Doe",
    email: "john@doe.com",
    createdAt: "2016-08-05T09:46:37.244Z"
  }
});
</script>
```` 

Without the `createdAt` trait users will see the survey immediately after sign-up.