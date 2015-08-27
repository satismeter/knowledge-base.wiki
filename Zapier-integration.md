In [Zapier](https://zapier.com) "make a Zap!". 
On the left side set Webhook/ Catch hook, on the right set the service you want to connect to SatisMeter (for our example we use Slack/ Send new message).

![Create new zap!](https://cloud.githubusercontent.com/assets/12846380/8159809/917885d4-136a-11e5-9481-d6f3dfbbcb3b.png)

Zapier generates web hook URL (something like this: https://zapier.com/hooks/catch/b5ot81/ ), go to SatisMeter, copy this URL into Settings/ Integrations/ Webhooks and save it.

In Zapier select your Slack account.

If you don't need to filter triggers, click Continue.

Specify, to what Slack channels, whom and how the messages are sent

![How messages are sent?](https://cloud.githubusercontent.com/assets/12846380/8159839/df82bf74-136a-11e5-9271-693016bcdbf1.png)

Done, just test your setting!

*One thing you should know, SatisMeter sends two triggers, first when user clicks on the score, second after they send feedback. You can filter the first one out on the step 4, if you want to react only on verbal feedback.*