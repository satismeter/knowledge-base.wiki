Step 1  
In [Zapier](https://zapier.com) "make a Zap!".
On the left side set Webhooks by Zapier / Catch hook, on the right set the service you want to connect to SatisMeter (for our example we use Slack/ Send new message).  

![Create new zap!](https://cloud.githubusercontent.com/assets/12846380/9525123/db7278c8-4ce2-11e5-8bf7-f0117b1bd325.png)

Step 2  
Zapier generates web hook URL (something like this: `https://zapier.com/hooks/catch/3ynorz/` ), go to SatisMeter, copy this URL into Settings / Integrations / Webhooks and save it.

Step 3  
In Zapier select your account for the service you want to integrate with (Slack for our example).

Step 4  
If you don't need to filter triggers, click Continue.  

![Create new zap!](https://cloud.githubusercontent.com/assets/12846380/9525572/02fe16fc-4ce5-11e5-80de-a32d419de0db.png)

Step 5  
Specify to what channels, whom and how the messages are sent  

![How messages are sent?](https://cloud.githubusercontent.com/assets/12846380/8159839/df82bf74-136a-11e5-9271-693016bcdbf1.png)

Done, just test your setting!  

You can check out the AdRoll setup that enables you to have custom pictures and link to Customer Intercom profile: [Zapier](http://plc.vc/how-we-use-nps-slack-intercom)
  
*One thing you should know, SatisMeter sends two triggers, first one when user clicks on the NPS score, second one after they send feedback. If you want to react only on verbal feedback, you can filter the first trigger out on the Step 4.*