### Undirectional data flow (two ends)
 :apple: Trigger to change the state      
 :apple: Receive the change the state     
### Reduce to a single store (single tone)
 :apple: Reducer and Flux   
 :apple: Redux !! 
### Action(s)  
 :black_circle: JavaScript Object   
 :black_circle: type : 'String'  
 :black_circle: payload <- anything and optional      
### Dispatching 
 :black_circle: Executing an action    
 :black_circle: Only use to change the state      
 :black_circle: Trigger by the View    
 :black_circle: Action is dispatched go through **all reducers!!**   
### Reducer 
 :black_circle: Pure Function : input => output operation     
 :black_circle: Two-Inputs : state and action    
 :black_circle: **state** : global object from the store    
 :black_circle: **action** : dispatched action by trigger    
 :black_circle: (thereby it MUST have type and optional payload)    
 :black_circle: Reducer is reducing the prev state to new one from incoming action      
 :black_circle: always make new state object to update    
 :black_circle: One reducer on one state !!   
 :black_circle: One reducer has multiple action types     
 :black_circle: which also means many different ways to create a new state   
   
 