* Primary actor: Broker system  
* Pre-condition: Stock order book is already created. Broker system is registered in the Trading System. Trading System is up and ready for incoming orders.  
* Goal:  A Limit Buy Order (**LBO**) is created and placed in the order book in the specified order book. 

Main Path  
1. Broker system posts a **LBO**.  
2. Trading system (**TS**) checks **LBO** integrity.   
4. Prices of the best order from the selling-queue and the incoming **LBO** are compared looking for an immediate match.  
5. If a match is not found, **LBO** is inserted into the buying-queue.  
3. An acknowledge (**ACK**) is sent to broker system.  

Extensions  
2.1. If **LBO** is invalid  
2.2. A negative acknowledge (**NACK**) is sent to broker system.  

4.1. If a match is found, both orders are paired by inserting them into the matched-queue.  
4.2. Sell order is removed from the selling-queue.  
4.3. An order result (**OR**) is sent to the broker system.  