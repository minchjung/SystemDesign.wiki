## Single-tier application  
　🎈 UI,Server,logic, DB all reside in the same software 
ex PC Games, MS Office, 
## Two-tier  
　🎈 Client and Server on different matchine   
　🎈 Client : UI and business logic   
　🎈 Server : DB  
## Three-tier  
　 🎈 UI, business logic, DB on all physically separted  
　🎈 UI => client by HTML,JS,CSS   
　🎈 business logic => backend by Apache   
　🎈 DB => MySQL  
Very popular 
## N -tier  
🟢 Components   
　🎈 Cache  
　🎈 Message queues  
　🎈 Load balancers    
　🎈 Search Servers  
　🎈 Heterogenous tech   

🟢 Why?     
　🎈 Single responsiblity principle  
　🎈 Seperation concerns  

🟢 Single Responsibility Principle    
　🎈 ensuring, safe, not impac on others ..   
　🎈 DB should not hold on the business logic     
　🎈 but just DB persisteny   

🟢 Seperation of concerns  
　🎈 scaling the service easy    

🟢 Layers and tiers ?   
　🎈 Layers : conceptual seperated organization  
　🎈 Tiers : physically seperated component  

