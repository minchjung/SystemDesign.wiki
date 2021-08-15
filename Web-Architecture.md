## Web Architecture 
🅰️Client-Server   
🅱️ Peer to Peer  

### Client 
🟢 User Interface     
🟢 Tech for client UI     
　🎈 Many of libraries based on JS      
　📢 Ract, Vue, Angular,JQuery    

### Types of Client
🟢 Thin Client   
　🎈 No business logic   
　🎈 every action needs to send the request    
　📢 three-tire *like*   
🟢 Thick Client   
　🎈 Some business logic     
　📢 two-tire *like*    

### Server  
🟢 What is a web server?   
　🎈 Receive the request  
　🎈 Provide the response  
　🎈 UI (*modern application*)  
　📢 Common : Web application Server (WAS)     
　📢 Others : Proxy, Mail, File, Virtual Server    

### Communication btw Clients and Server  
🟢 Request-response model   
🟢 HTTP protocol  
　🎈 Entire communication happens over HTTP protocol    
　🎈 HTTP is a protocol fetching of resources  
🟢 REST API     
🟢 Must hit API-Endpoints      

### REST API  
🟢 Representation State Transfer   
🟢 It is **Interface**      

🟢 Clients <-> Backend Endpoints    
　🎈 Backkend Endpoints : URL of a service    
🟢 Decoupling clients and backend      
　🎈 No worry of types of clients   
　🎈 hit the endpoints !!   
　🎈 any clients use the resources  
　📢 Generally resources = JSON (*modern*)  
　🍒 Backend simple works just to provide the endpoiint   
　🍒 Multiple clients  
🟢 like **gateway**     
　🎈 Encapsulates the business logic  
　🎈 Handle all requests ahead   
　　📢 authorization, authentication, sanitizing data

<img src="https://emoji-maker.com/emoji_detail?f=20210815070740436162"/>