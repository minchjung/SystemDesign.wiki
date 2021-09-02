### Web Architecture 
🅰️Client-Server   
🅱️ Peer to Peer  

### Client 
🟢 User Interface     
🟢 Tech for client UI     
　🎈 Many of libraries based on JS      
　📢 React, Vue, Angular,JQuery    

### Types of Client
🟢 Thin Client   
　🎈 No business logic   
　🎈 every action needs to send the request    
　📢 three-tier *like*   
🟢 Thick Client   
　🎈 Some business logic     
　📢 two-tier *like*    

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
🏁 Representation State Transfer   
🏁 HTTP 사용되는 모든 자원을 URI로 표현하고,   
　　HTTP Method를 통해 요청과 응답을 정의하는 방식  
🟢 It is the **Interface**      
🟢 Clients <-> Backend Endpoints    
　🎈 Backkend **Endpoints** : **URL** of a service    
🟢 Decoupling clients and backend      
　🎈 No worry of types of clients     
　🎈 hit the endpoints !!    
　🎈 any clients use the resources  
　📢 Generally resources = **JSON** (*modern*)     
　🍒 Backend simple works just to provide the endpoiint   
　🍒 Multiple clients  
🟢 **Gateway**      
　🎈 **Encapsulates** the business logic        
　🎈 Handle all requests ahead  
　📢authorization, authentication, sanitizing data     
### REST API Design Guidelines 
　[ 🔗 ](https://blog.restcase.com/5-basic-rest-api-design-guidelines/) 5 Bsic REST API Design Guidelines    
　[ 🔗 ](https://cloud.google.com/apis/design) Google API Guidelines  
## #️⃣ Symbol
　🏁 대표 or 정의 　⏯️ 순서 or 방향 　🍒장점 🍂단점 　📢 예제 　🎈 열거
  ⚛️ 대조