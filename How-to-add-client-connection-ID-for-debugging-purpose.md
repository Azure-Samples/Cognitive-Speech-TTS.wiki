When calling Azure TTS REST API, one can add client connection ID for debugging purpose. 

Set below HTTP Header in the request. 

    X-ConnectionId:guid   

guid is a string like ca8bb19b4a7b489f85db18efceed7254.  In C#, you can create a GUID object, convert it to string. 

so when one issues support request, he can include the connection ID of the request for debugging from the support team. 

