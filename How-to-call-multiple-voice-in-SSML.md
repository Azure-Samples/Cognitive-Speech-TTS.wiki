Customer may want to use multiple voices in one SSML to deliver some interesting experiences like role play story telling. Azure TTS support combing multiple voices with SSML. 

# Multiple Standard Voices

To use multiple standard voices, one should have SSML composed to refer to the voices to be used. 

`` 
<speak version="1.0" xmlns="https://www.w3.org/2001/10/synthesis" xml:lang="en-US">
    <voice name="en-US-AriaNeural">
        This is the text that is spoken.
    </voice>
    <voice name="en-US-GuyNeural">
        This is the text that is spoken.
    </voice>
</speak> ``

then everything is the same like SSML with single voice. 

# Multiple Custom Voices
For customer voice, currently the custom endpoint needs to have the custom voice deployment id.
Refer to: 
https://docs.microsoft.com/bs-latn-ba/azure/cognitive-services/speech-service/regions#custom-voices

To access multiple custom voices in the SSML like above,  the endpoint also needs to have multiple deployment IDs. 
For example: 

https://eastasia.voice.speech.microsoft.com/cognitiveservices/v1?deploymentId=c30728d-31f9-49bc-8bc6-cc8cf5a99d11&deploymentId=c30728d-31f9-49bc-8bc6-cc8cf5a99d12&deploymentId=c30728d-31f9-49bc-8bc6-cc8cf5a99d13

If there are too many voices (more than 10) to put into the URL,  it is recommended to have some code to construct the URL dynamically based on the SSML content. 

# Other Notes
Currently we don't support to mix custom voice and standard voice in one SSML
