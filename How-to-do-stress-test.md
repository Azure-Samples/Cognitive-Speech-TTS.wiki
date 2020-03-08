# What is stress test?
In a production system, it is important to make sure the service working well under the target traffic.
So it would be valuable to do some stress test on the system end to end before official launch.

We can do such stress test with our customers if they face issues. 

# How to do stress test?
## long time stress
A simple test case is to invoke TTS service with long enough time to see there are any issues with the client code or the service. We commit a high SLA on our service. But sometimes, there could issues with the network or client code etc. So it is good to run though such as test case to make sure there is no surprise. 

Sample:  https://github.com/Azure-Samples/Cognitive-Speech-TTS/tree/master/Samples-Http/NETCore


