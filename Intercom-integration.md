Integrating SatisMeter with Intercom should be a breeze.

First step is to set up SatisMeter in-app survey and have Intercom account. If you are Segment user, you can just enable SatisMeter service in Segment, and you are ready for the next step. Other users have to sign up for SatisMeter account and copy the code we provide into their web app.

Once SatisMeter is up and running, go to Integrations in SatisMeter settings, and fill in Intercom app ID and Intercom write key, so that SatisMeter can add survey responses into Intercom user database and views.

### SatisMeter attributes sent to Intercom
When a user completes a survey the following attributes and events are added to the user:

- `NPS_rating`: NPS rating (0-10)
- `NPS_comment`: verbal feedback that user left  
- `NPS_date`: date when the NPS survey was filled out 

We also record the following events  
- `Viewed NPS Survey`: The survey was shown to the user  
- `Closed NPS Survey`: User closed the survey without filling it  
- `Answered NPS Survey`: User filled the rating of NPS Survey  
- `Completed NPS Survey`: User completed the survey (including the follow-up question)

For more information how SatisMeter works with Intercom, please read our [blogpost](http://blog.satismeter.com/post/119836333298/what-does-satismeter-bring-to-intercom-users) on this topic.