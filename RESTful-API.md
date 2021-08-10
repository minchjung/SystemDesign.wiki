## REST API 
The `REST-API` acts as a `gateway`, or a `single-entry point` into the system.    
It acts as the `interface`, and the **communication** between the **client** and the **server** *happens over **HTTP***.   

## HTTP Pull Mechanism  
The **clients** send **request** **first** and the **Server** **responds** with the **data** 
`Clients` `pull` `the data` from the server  
## Problem? 
Every **request** **and** **response** consume the `bandwidth`.  
By that, it costs business money and adds more load on the server    

What if the client keeps pulling the data from sever, which doesnt yet to update or has nothing available, too?  

Thing is here that the client dont know this, and keeps sending the request over and over!   
## HTTP Push Mechanism
HTTP Push Mechanism tackles this problem above,   
The client sends a single request for certain info to the server    
The server calls him back when the event happens     
This is also known as `callback` system.  
The client sends the request by several methods to maintain this mechanism.
* Asynchronous JavaScript & XML 
* Web Sockets
* HTML5 Event Source
* Message Queues
* Streaming over HTTP
## HTTP Pull polling with AJAX
`Polling` : request the info dynamically from the server after the regular intervals 
`Clients` uses this tech by AJAX  
## HTTP Push by the following method 
* `TTL` Time To Live
* Persistent connection 
* Hearbeat Interceptors 
* Resource intensive   
  
`Browser` Kills the connection when the response takes longer than `TTL` < usually HTTP pulls mech>  
`Persistent connection` needs when it needs longer time than the `TTL` < HTTP Push mech>   

