Geckoboard integration allows SatisMeter users to see the current NPS results on their Geckoboard dashboard.

![Geckoboard dashboard](https://cloud.githubusercontent.com/assets/12846380/12266490/be610fc4-b943-11e5-80f3-8309b238629d.png)

To add the NPS stats, click on the green "Add widget" button on your Geckoboard and choose "Custom Widgets".
The two widget types supported at the moment are the Line chart for the NPS trend graph and Geck-O-Meter for the NPS score.

## NPS trend graph
![NPS line chart](https://cloud.githubusercontent.com/assets/12846380/12267404/4180f442-b948-11e5-8d02-ae69fba134c9.png)
### Settings:
* Method: Polling
* URL data feed: https://app.satismeter.com/api/geckoboard/XXXXXX/trend?interval=year 
_Replace the XXXXXX with your Project ID from SatisMeter / Settings / Integrations / API keys, see [here](https://cloud.githubusercontent.com/assets/12846380/12276147/7a9fb282-b974-11e5-9064-7091d20ae04c.png)._  
_To change the time interval of the graph, replace the word "year" at the end of URL with "month", "week" or "day"._
* API key (optional): YYYYYY  
_Replace YYYYYY with the Read key from SatisMeter / Settings / Integrations / API Keys, see [here] (https://cloud.githubusercontent.com/assets/12846380/12276147/7a9fb282-b974-11e5-9064-7091d20ae04c.png)._
* Append URL tokens: No
* Data Feed format: JSON
* HTTP Request Type: GET
* Y-axis minimum (optional): -100
* Y-axis maximum (optional): 100

## NPS score
![NPS Geck-O-Meter](https://cloud.githubusercontent.com/assets/12846380/12267405/41812ade-b948-11e5-9b6e-1f00aef7b3b7.png)

### Settings:
* Method: Polling
* URL data feed: https://app.satismeter.com/api/geckoboard/XXXXXX/score?interval=year  
_Replace the XXXXXX with your Project ID from SatisMeter / Settings / Integrations / API keys, see [here](https://cloud.githubusercontent.com/assets/12846380/12276147/7a9fb282-b974-11e5-9064-7091d20ae04c.png)._  
_To change the time interval for which the score is counted, replace the word "year" at the end of URL with "month", "week" or "day"._  
* API key (optional): YYYYYY  
_Replace YYYYYY with the Read key from SatisMeter / Settings / Integrations / API Keys, see [here] (https://cloud.githubusercontent.com/assets/12846380/12276147/7a9fb282-b974-11e5-9064-7091d20ae04c.png)._
* Append URL tokens: No
* Data Feed format: JSON
* HTTP Request Type: GET