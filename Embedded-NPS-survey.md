By default our survey is shown as a popup window in the bottom portion of the web page.

Alternatively the survey can be embedded directly into a web page so that it feels as a natural part of the page. 

![Embedded syrvey](https://cloud.githubusercontent.com/assets/10656/11482933/dad69346-97a5-11e5-9866-8a778944ac12.png)

The can be done by the following snippet:

```js
satismeter({
  token: ".....",
  user: { ..... },
  skin: 'panel', // panel skin shows the survey in-place instead of as a pop-up
  method: 'Form',
  parent: document.getElementById('parent') // parent element controls in which place the survey is shown
});
```
