# How to get the request ID for debugging purpose

When using Azure TTS service, one can record the request ID of each synthesis turn for debugging purpose.

## Using speech SDK

We recommend to use the speech SDK as it can reduce your developing work and improve the performance.
You can record the [ResultId](https://docs.microsoft.com/dotnet/api/microsoft.cognitiveservices.speech.speechsynthesisresult.resultid?view=azure-dotnet#Microsoft_CognitiveServices_Speech_SpeechSynthesisResult_ResultId) property of `SpeechSynthesisResult` and attach it when you open a [GitHub issue](https://github.com/Azure-Samples/cognitive-services-speech-sdk/issues), [Stack Overflow question](https://stackoverflow.com/questions/tagged/microsoft-cognitive+speech), or [Azure ticket](https://docs.microsoft.com/azure/azure-supportability/how-to-create-azure-support-request).

More generally, you can [enable logging of the SDK](https://docs.microsoft.com/azure/cognitive-services/speech-service/how-to-use-logging) and send the log to our support team when you need help.

You can refer to [Speech SDK references](https://docs.microsoft.com/azure/cognitive-services/speech-service/speech-sdk) for other programming languages.

## Using Azure TTS REST API

If the speech SDK doesn't support your programming language or platform, you can call [Azure TTS REST API](https://docs.microsoft.com/azure/cognitive-services/speech-service/rest-text-to-speech) directly.

When calling Azure TTS REST API, one can add request ID for debugging purpose.

Set below HTTP Header in the request.

    X-ConnectionId:guid   

guid is a string without hyphens like ca8bb19b4a7b489f85db18efceed7254. In C#, you can create a [GUID object](https://docs.microsoft.com/dotnet/api/system.guid.newguid), convert it to string.

So when one issues support request, he can include the request ID of the request for debugging from the support team.
