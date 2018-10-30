## Managing services
You can use Emulator to keep track of and manage services that your bot depends on. Behind the scenes, Emulator relies on and updates your .bot file. See [here](https://github.com/Microsoft/botbuilder-tools/blob/master/packages/MSBot/docs/bot-file.md) to learn more about bot file. 

You can also use the [MSBot CLI](https://github.com/Microsoft/botbuilder-tools/tree/master/packages/MSBot) to add/ update connected services that your bot depends on.

See [here](https://github.com/Microsoft/botbuilder-tools/blob/master/packages/MSBot/docs/botframework-configuration.md) to learn more about consuming your .bot file in your bot. 

Emulator can automatically find and list all services tied to your azure account. See [here](Login-to-Azure.md) to learn more about logging into your azure account. 

### LUIS
To add a [LUIS.ai](https://luis.ai) service configuration, click on [+] under services and choose Language Understanding (LUIS)
- If you are logged in, Emulator will find and list all LUIS applications tied to your subscription
- You can manually add the service by clicking on **add a LUIS app manually**. See [here](https://docs.microsoft.com/en-us/azure/cognitive-services/luis/luis-concept-keys#authoring-key) to learn more about finding relevant IDs and keys. 

<p align="center">
    <img alt="Connect_Localhost" src="./content/V4-Emulator-Add-service.png" style="max-width:300px;" />
</p>

### QnA
To add a [qnamaker.ai](https://qnamaker.ai) service configuration, click on [+] under services and choose QnA Maker
- If you are logged in, Emulator will find and list all QnA Maker Knowledge bases tied to your subscription
- You can manually add the service by clicking on **connect to a QnA Maker knowledge base manually**. See [here](https://docs.microsoft.com/en-us/azure/cognitive-services/qnamaker/how-to/key-management) to learn more about finding relevant IDs and keys. 

### Dispatch
To add a [LUIS.ai](https://luis.ai) application created using the [Dispatch CLI](https://github.com/Microsoft/botbuilder-tools/tree/master/packages/Dispatch), click on [+] under services and choose Dispatch
- If you are logged in, Emulator will find and list all Dispatch applications tied to your subscription
- You can manually add the service by clicking on **connect to a dispatch model manually**. See [here](https://docs.microsoft.com/en-us/azure/cognitive-services/luis/luis-concept-keys#authoring-key) to learn more about securing your authoring, subscription and relevant IDs and keys. 


### Other service types
.bot file supports keeping track of additional services including storage, Azure application insights, generic service types. Emulator does not support managing these services yet. However you can use the [MSBot CLI](https://github.com/Microsoft/botbuilder-tools/tree/master/packages/Dispatch) to add and manage them. 