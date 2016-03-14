Integrating SatisMeter with Intercom should be a breeze.

First step is to set up SatisMeter in-app survey and have Intercom account. Once SatisMeter is up and running, go to Integrations / Intercom in SatisMeter settings, click Connect with Intercom, and grant access to your Intercom project so that SatisMeter can add survey responses into Intercom user database and views.

### SatisMeter attributes sent to Intercom

When a user completes a survey the following attributes are added to the user:
- `NPS_rating`: NPS rating (0-10)
- `NPS_comment`: verbal feedback that user left  
- `NPS_date`: date when the NPS survey was filled out 

We also record the following events:  
- `Viewed NPS Survey`: The survey was shown to the user  
- `Closed NPS Survey`: User closed the survey without filling it  
- `Answered NPS Survey`: User filled the rating of NPS Survey  
- `Completed NPS Survey`: User completed the survey (including the follow-up question)

For more information how SatisMeter works with Intercom, please read our [blogpost](http://blog.satismeter.com/post/119836333298/what-does-satismeter-bring-to-intercom-users) on this topic.