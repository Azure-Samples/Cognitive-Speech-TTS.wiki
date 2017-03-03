http connection usually takes time.  when possible, do belows

1. try to establish connection before posting actual content 
2. reuse the http connection
   For example, in C#, reuse HttpClient object for each request. don't create a new one. 