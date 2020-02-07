The overall architecture is important to ensure good end to end experience like latency, reliability etc. 

# What is the caller of TTS Service?
It could be from client or a service.
For service, it could be an integrated service like direct line speech or a 3rd party application service.

# Where is the caller calling from?
Is it from Azure DC or from 3rd party cloud?  
In general, it is better to keep the region close to minimize latency. 

# What is the audio encoding format?
To minimize latency or bandwidth, a streaming and compressed format is recommended. 
[[how-to-choose-different-audio-output-format]] 

# How to debug issues
we recommend to add trace ID for each request. so it is good to debug an issue later
[[How to get request ID for debugging purpose]]
 

