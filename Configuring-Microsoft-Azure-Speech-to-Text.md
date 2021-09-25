Microsoft Azure Speech to Text is a service with a free tier that enables you to solve audio challenges. The following guide will help you to configure the extension to use this service.

## Get an API key

1. Go to [Microsoft Azure](https://azure.microsoft.com/en-us/) and sign up for free with your Microsoft account, you may need to add a credit card to activate the account
1. Go to [Create](https://portal.azure.com/#create/Microsoft.CognitiveServicesSpeechServices) to create a new speech service
1. Give the service a unique name, select a location, select the free pricing tier, and create a new resource group, such as `cognitive-services`, then click on `Create` and wait for the resource to be created
1. Go to [Cognitive Services](https://portal.azure.com/#blade/Microsoft_Azure_ProjectOxford/CognitiveServicesHub/SpeechServices) and click on the newly created resource
1. Go to `Keys and Endpoint` and click on `Show Keys`
1. Copy the first displayed key, this is the API key

## Configure the extension

1. Open the extension's options
1. Under `Speech service` select `Microsoft Azure Speech to Text`
1. Under `API location` select the location of the service you have created
1. Paste the API key you have previously copied from Microsoft Azure into the `API key` field

The extension is ready to use, and the options page can now be closed.
