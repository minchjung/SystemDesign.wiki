## HTTP PULL

🟢 **Typical HTTP communication**       
　🏁 Multiple requests till that gets the response        
　🍂 Bandwidth consumption   
　🍂 Business costs    

🔴 **TTL** : **Time** **To** **Live**   ⚛️Persistent connection   
　🎈 every request on HTTP-PULL has it    
　🎈 30~ 60s (Typical Time dur)       
　🎈 After TTL, Browser kill the connections (client - server)   

🟢 **Tech**- **Polling**     
　🏁 Dynamic tech of requesting on regular interval      
　🅰️ by **human** **interval** (Click!)         
　🅱️ by **AJAX** **interval**      
　　👉 **AJAX**       
　　　- Asynchronous Javascript and XML         
　　　- Adding the asynchronous behavior to the web   page      

## HTTP PUSH     
🟢 **Single** **request**  **on** **a** **response**         
　🎈 Push response when event happens on server         
　🎈 Known as Callback      
　🍒 Save Business costs     
　📢 Notification alert  

🔴 **Persistent** **connection**  ⚛️TTL      
　🎈 Typical communication based on HTTP-PUSH  
　🎈 Open further single communication  
　🔅 Heartbeat Interceptors    
　　- Send the blank request to prevent killing the connection   
　🍂 Very!! Resource Intensive    
　📢 Brower based Game   

🟢 **Tech**   
　📢 Ajax Long polling    
　📢 HTML5 Event Source  
　📢 Web Sockets  
　📢 Message Queues    
　📢 Streaming     

## HTTP PUSH by Tech  
🟢 **WebSocket**  
　🏁 Open connection ALAP   
　🎈 Persisten bi-Directional  
　🎈 Low latency   
　🍂 Works on TCP not on HTTP   
　　　=> server, clients both support Web Sockets    
　📢 message chat, live streaming, browser-based game   

🟢 **AJAX** - **Long** **polling**     
　🏁 Longer than polling   
　🍒 Smaller request  
　🍒 Reduce bandwidth consumption    
　📢 When it needs long term of the data fetch  

🟢 **SSE**  
　🏁 Server-Sent-Event    
　🎈  One-direction  
　🍒 무의미한 응답요청등 미연방지   
　🍂 Server needs **HTML5 Event-Source API Tech**   
　📢 real time Notification, displaying Stock

🟢 **Streaming** **over** **HTTP**   
　🏁 for needs of streaming large data  
　🎈 Download the chunks to play ahead   
　🎈 needs agree with both client and server    
　📢 Large multicontent (media, image)   

## Client-side rendering  
🟢 Components of Browser to render a web    
　🎈 Browser engine  
　🎈 Rendering engine  
　🎈 JS interpreter      
　🎈 Networking, UI Backend  
　🎈 Data storage   
　🎈 etc   

## Server vs Client-side rendering  
　🍒 Server => static    
　🍒 Client => dynamic change web   
　🎈 modern web based on AJAX       

## REVIEW of REST API  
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