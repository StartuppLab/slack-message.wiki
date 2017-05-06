# Welcome to the SlackMessage wiki!

## Steps to configure Slack Messaging:
1. Instal nuget package SlackMessage, for instance: runing the following command in the Package Manager Console

1. Configure your slack account. Visit https://{your-name}.slack.com/apps where {your-name} is a name of your slack account. Add a new application which is called 'Incoming WebHooks' and configure it (specify a channel which you are going to use). The final step of configuration slack shows you Webhook URL to send messages. This URL we need for our next step (set it as a value for the key 'slack:WebhookUrl'). 

1. Add to your web config next keys:

* `<add key="slack:WebhookUrl" value="https://hooks.slack.com/services/{your-id}" />`

* `<add key="slack:ChannelName" value="#{channel-name}" />`

* `<add key="slack:Username" value="{user-name}" />`

4. If do not have web.config in case it is not a web application fell free to change ConfigurationManager.AppSettings["slack:WebhookUrl"], ConfigurationManager.AppSettings["slack:ChannelName"], ConfigurationManager.AppSettings["slack:Username"]  on values which you need.

5. In a place where you want to send a message to Slack you need to create an instance of ISlackMessageSender. You can use any IoC tools (preferably for sure) or manually create one for this purpose (something like ISlackMessageSender _slackSender = new SlackMessageSender()).

6. Send a message to your slack channel. _slackSender.Send("It's the first message to my slack channel");