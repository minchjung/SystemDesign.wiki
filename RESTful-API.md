## REST API 
The REST-API acts as a gateway, or a single-entry point into the system.    
It acts as the interface, and the communication between the client and the server happens over HTTP.   

After REST APIs became widely used, there was no need to worry about the type of the client.   
Just provide the endpoints and the response will generally contain data in the JSON  
or any other standard data transport format.    
Additionally, the client will handle the data in whatever way they want.  

## HTTP pull Mechanism  
The clients send request first and the Server responds with the data 
Clients pull the data from the server  
## HTTP pull Mechanism Problem? 
Every request and response consume the bandwidth.  
By that, it costs business money and adds more load on the server    
What if the client keeps pulling the data from sever, which doesnt yet to update or has nothing available?  
Thing is here that the client dont know this, and keeps sending the request over and over!   