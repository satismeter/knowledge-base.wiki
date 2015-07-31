SatisMeter integrates with many tools either directly or through our Segment.com integration.

But when you have a tool that is not supported or even an in-house tool the Webhooks are here to help. Webhooks will notify your service every time a user gives you a new feedback.

Webhooks can be configured in Integrations section of SatisMeter settings. You just enter a URL of your web service and we will send the data to this URL.

## Example

Here is an example of the data we are sending to the web hook.

```json
{
  "response": {
    "rating": 9,
    "feedback": "You are awesome!",
    "completed": true,
    "created": "2015-07-31T19:48:07.648Z",
    "method": "In-app",
    "referrer": "https://app.satismeter.com/sample",
    "project": "00000000000000",
    "ip": "88.100.78.186",
    "location":{
      "country": "US",
      "city": "Springfield",
      "long": "Springfield, United States",
      "short": "Springfield"
    },
    "user":{
      "name": "Homer Simpson",
      "email": "homer@simpson.com",
      "userId": "1234"
    },
    "category": "promoter",
    "id": "00000000000000"
    },
    "traits":{}
  }
}
```

The webhook is actually called twice for each filled response:

1. When a user rates you on 0-10 scale
2. When a user fills in the verbal feedback (marked as `"completed": true`)
