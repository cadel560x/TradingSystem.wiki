* Primary actor: Broker system  
* Pre-condition: Stock order book is already created. Broker system is registered in the Trading System. Trading System is up and ready for incoming orders.  
* Goal:  A Limit Sell Order (**LSO**) is created and placed in the order book in the specified order book. 

Main Path  
1. Broker system posts a **LSO** request.  
2. Trading system (**TS**) checks **LSO** request integrity.   
3. **LSO** is created in the stock order book specified by the request.  
4. Prices of the best order from the buying-queue and the incoming **LSO** are compared looking for an immediate match.  
5. If a match is not found, **LSO** is inserted into the selling-queue.  
3. An acknowledge (**ACK**) is sent to broker system.  

Extensions  
2.1. If **LSO** is invalid a negative acknowledge (**NACK**) is sent to broker system.  

4.1. If a match is found, both orders are paired by inserting them into the matched-queue.  
4.2. Buy order is removed from the buying-queue.  
4.3. An order result (**OR**) is sent to the broker system.  
