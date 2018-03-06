* Primary actor: Broker system  
* Pre-condition: Stock order book is already created. Broker system is registered in the Trading System. Trading System is up and ready for incoming orders.  
* Goal:  A Market Sell Order (**MSO**) is created and placed in the order book in the specified order book. 

Main Path  
1. Broker system posts a **MSO**.  
2. Trading system (**TS**) checks **MSO** integrity.   
4. The best order from the selling-queue is matched against and the incoming **MSO** immediately.  
5. Both orders are paired by inserting them into the matched-queue.  
6. Sell order is removed from the selling-queue.  
7. An order result (**OR**) is sent to the broker system.  

Extensions  
2.1. If **MSO** is invalid a negative acknowledge (**NACK**) is sent to broker system.   