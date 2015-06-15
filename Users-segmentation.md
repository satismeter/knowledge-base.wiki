_We are working on segmentation based on attributes right now._

You can send custom attributes to our API and see it next to each response on our dashboard or as an attribute using other services via integration. 

Here is a sample of code snippet that sends customer plan:

```javascript
satismeter({
  token: 'XXXXX',
  user: {
    id: '123'
  },
  attributes: {
    plan: 'Business'
  }
});
```