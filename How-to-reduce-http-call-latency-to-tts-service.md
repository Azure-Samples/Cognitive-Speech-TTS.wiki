HTTP connection usually takes time. When possible, try following steps:

1. Try to establish connection before posting actual content (using a warm up request).
2. Reuse the HTTP connection
   For example, in C#, reuse HttpClient object for each request. Don't create a new one. 