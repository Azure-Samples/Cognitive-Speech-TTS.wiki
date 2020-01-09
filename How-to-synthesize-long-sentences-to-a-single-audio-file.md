# How to synthesize long sentences to a single audio file

The [Microsoft cognitive text-to-speech service](https://azure.microsoft.com/services/cognitive-services/text-to-speech/) has some limits, e.g.

- The request SSML body cannot exceed 1,000 characters.
- The [voice elements](https://docs.microsoft.com/azure/cognitive-services/speech-service/speech-synthesis-markup#use-multiple-voices) in a single request should less or equal than 5.

In some scenarios where we want to synthesize a long paragraph into a single audio file. We can use the [speech SDK](https://docs.microsoft.com/azure/cognitive-services/speech-service/speech-sdk) to solve this problem.

Firstly, create an `audioConfig` using `AudioConfig.FromWavFileOutput`, based on which, create a synthesizer.
Then call `speak` method many times with shorter sentences, the generated audio for multi speaks will be saved in a single audio file.

The C# sample code [here](https://github.com/Azure-Samples/cognitive-services-speech-sdk/blob/master/samples/csharp/sharedcontent/console/speech_synthesis_samples.cs#L210).
Other language samples are also available in [the sample repo](https://github.com/Azure-Samples/cognitive-services-speech-sdk).