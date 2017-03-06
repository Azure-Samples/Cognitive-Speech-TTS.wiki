The TTS service supports various audio format. The audio format could vary in the bitrate and also streaming vs non-streaming.

In streaming mode, the service will send the first audio bytes as soon as possible. the client can start to render when it caches enough data to render. This can reduce user percieved latency siganificantly. While in non streaming mode,  the service will send all audio data until it finishes synthesizing. 

Streaming format:
*    raw-16khz-16bit-mono-pcm
*    raw-8khz-8bit-mono-mulaw
*    raw-16khz-16bit-mono-truesilk
*    audio-16khz-128kbitrate-mono-mp3
*    audio-16khz-64kbitrate-mono-mp3
*    audio-16khz-32kbitrate-mono-mp3

the truesilk format needs to be decoded using silk codec.  we will publish samples later. 

Non streaming format:
*    riff-16khz-16bit-mono-pcm
*    riff-8khz-8bit-mono-mulaw

If you want more format to be supported, feel free to open issues to track!

