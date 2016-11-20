To create a Logic App (workflow) to publish items from the API to Twitter, as shown in the demonstration on stage:

* Create a new logic app (https://azure.microsoft.com/en-us/documentation/articles/app-service-logic-create-a-logic-app/)

* Edit the logic app definition and select "Blank Logic App" rather than an existing template

* In the trigger search box in the blank logic app, search for "service bus" and select "Service Bus - When a message is received in a topic subscription (auto-complete)"

* Enter in the connection details for the service bus queue on which the news items are published

* Add an additional action, selecting from "Show API Management APIs in my subscription" instead of "Show Microsoft Managed APIs".  Now select the GET /api/NewsArticle operation, and enter the subscription key for your API Management instance when prompted.

* Add a new step; this time selecting "Add a for each" under the "… More" option within the Logic App designer.  Select "body" from the "Get News" step as the output from previous steps for the "for each" loop.

* Select "Add an action" within the "for each" loop and select "Twitter - post a tweet" from the "Show Microsoft Managed APIs" selection. Select "title" from "Get News"  in the dynamic content section as the "Tweet text" to be tweeted.

* You are now done.  Select "save" in the top left corner of the Logic Apps Designer to save the workflow and start it running.
* * 