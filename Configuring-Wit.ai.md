Wit.ai is a free service provided by Facebook that enables you to solve audio challenges. The following guide will help you to configure the extension to use this service.

## Get an API key

1. Go to [wit.ai](https://wit.ai)
1. Press `Continue With Facebook` and connect to Wit.ai with your Facebook account
1. Go to [wit.ai/apps](https://wit.ai/apps) and click on `New App`
1. Choose a name and select a language (English works best), set the app visibility to private, then press `Create`
1. Go to `Management` > `Settings` (`https://wit.ai/apps/<App ID>/settings`)
1. Under the `Client Access Token` section click on `Generate new token`
1. Click on the newly created token to copy it, this is the API key

## Configure the extension

1. Open the extension's options
1. Under `Speech service` select `Wit Speech API`
1. Under `API language` select the language you have picked for the Wit.ai app, then press `ADD API`
1. Paste the API key you have previously copied from Wit.ai into the `API key: <language>` field

The extension is ready to use, and the options page can now be closed.