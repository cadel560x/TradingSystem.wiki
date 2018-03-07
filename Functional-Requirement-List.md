There is no standard for equity trading systems. Each stock exchange has its own rules. I have taken these from the National Stock Exchange of India ([NSE](https://www.nseindia.com/products/content/equities/equities/trading_system.htm)).

* System should be able to process multiple requests simultaneously for different stock order-books.  
* System should handle request concurrency for same price in a given stock order-book.  
* Order requests posted by the broker system are checked for integrity correctness, this is, the Trading System checks that orders are well-formed.  
  * Well-formed order requests are accepted and an acknowledge notification (**ACK**) is sent to the broker system.    
  * Badly-formed order requests are rejected and a negative acknowledge notification (**NACK**) is sent to the broker system.  
* System should allow bulk requests of maximum ten orders per oder-book.

1. Orders are created first numbered and time-stamped on receipt and then immediately processed for potential match.  

2. Order Time Conditions  
 2.1. DAY - A Day order, as the name suggests, is an order which is valid for the day on which it is entered. If the order is not matched during the day, the order gets cancelled automatically at the end of the trading day.  
 2.2. GTC - A Good Till Cancelled (GTC) order is an order that remains in the system until it is cancelled by the broker system. It will therefore be able to span trading days if it does not get matched. The maximum number of days a GTC order can remain in the system is notified by the Exchange from time to time.  
 2.3. GTD - A Good Till Days/Date (GTD) order allows the broker system to specify the days/date up to which the order should stay in the system. At the end of this period the order will get flushed from the system. Each day/date counted is a calendar day and inclusive of holidays. The days/date counted are inclusive of the day/date on which the order is placed. The maximum number of days a GTD order can remain in the system is notified by the Exchange from time to time.  
 2.4. IOC - An Immediate or Cancel (IOC) order allows a broker system to buy or sell a security as soon as the order is released into the market, failing which the order will be removed from the market. Partial match is possible for the order, and the unmatched portion of the order is cancelled immediately.  

3. Order Price Conditions  
 3.1. Limit Price/Order – An order that allows the price to be specified while entering the order into the system.  
 3.2. Market Price/Order – An order to buy or sell securities at the best price obtainable at the time of entering the order.  
 3.3. Stop Loss (SL) Price/Order – The one that allows the broker system to place an order which gets activated only when the market price of the relevant security reaches or crosses a threshold price. Until then the order does not enter the market.  

4. Order Quantity Conditions  
 4.1. Disclosed Quantity (DQ)- An order with a DQ condition allows the broker system to disclose only a part of the order quantity to the market. For example, an order of 1000 with a disclosed quantity condition of 200 will mean that 200 is displayed to the market at a time. After this is traded, another 200 is automatically released and so on till the full order is executed. The Exchange may set a minimum disclosed quantity criteria from time to time.  
 4.2. MF - Minimum Fill (MF) orders allow the broker system to specify the minimum quantity by which an order should be filled. For example, an order of 1000 units with minimum fill 200 will require that each trade be for at least 200 units. In other words there will be a maximum of 5 trades of 200 each or a single trade of 1000. The Exchange may lay down norms of MF from time to time.  
 4.3. AON - All or None orders allow a broker system to impose the condition that only the full order should be matched against. This may be by way of multiple trades. If the full order is not matched it will stay in the books till matched or cancelled.  

5. An instance of an order book is created for each stock that is traded.  

6. The best buy order is matched with the best sell order. The best buy order is the one with the highest price and the best sell order is the one with the lowest price.  
6.1. Orders with the highest bid (buy) price are kept at the top of the queue and will be executed first. For equal priced bids, the order that arrives first is executed first.  
6.2. Orders with the lowest sell (ask) prices will be sold first. For orders with the same ask price, the order that arrives first will be sold first.  

7. Orders are stored in price-time priority in the following sequence:  
   * Best Price
   * Within Price, by time priority.  
 Price priority means that if two orders are entered into the system, the order having the best price gets the higher priority. Time priority means if two orders having the same price are entered, the order that is entered first gets the higher priority.  
7.1. Buy orders are sorted in descending order by their bid price and ascending order by time stamp for orders that have the same price.  
7.2. Sell orders are sorted in ascending order by their ask price, and like buy orders, by ascending order by time stamp for orders with the same price.  

8. An order may match partially with another order resulting in multiple trades.  
8.1. Market orders may be partially filled, at different prices.  
8.2. Limit orders may be partially filled or not filled at all.  

9. Broker system can proactively enter orders in the system, which will be displayed in the system till the full quantity is matched by one or more of counter-orders and result into trade(s) or is cancelled by the broker system.

10. Alternatively, broker systems may be reactive and put in orders that match with existing orders in the system.  

11. Broker systems can place immediate order cancellations or scheduled order cancellations.  

12. Matched orders are removed from their respective queue and inserted into a matched orders queue.

13. Processing the matched orders queue results in a persistent register of the matched orders.

14. Broker systems can update an order before it's matched.  
14.1. Broker systems can modify the share volume of the order, the order fill type (partial or all-or-nothing), the expiration time and the price.  
14.2. If broker systems change the order's price, the existing order will be cancelled and replaced by a new one, losing its queuing placement.  

15. Orders are processed in the order below:  
15.1. Cancel order queue  
15.2. Market order queues   
15.2.1. Buy  
15.2.2. Sell  
15.3. Limit order queue  
15.3.1. Buy  
15.3.2. Sell  
15.4. Stop order queue  
15.4.1. Buy  
15.4.2. Sell   
15.5. Matched orders queue  

16. Acknowledgments. An order acknowledgment (**ACK**) or an error status (**NACK**) is returned immediately when the order is received. The acknowledgment is sent in response to order submissions or cancels.  

17. Order Result.  An order result (**OR**) is returned when an order is filled (or at least partially filled), when the order is canceled or when the order expires. Market/Limit orders (or stop orders that convert to market orders) may have more than one fill, at different prices.  

18. Trade listing. Upon broker system request the system should be able to deliver the following lists  
18.1. Broker's orders  
18.1.1. Broker's pending orders ( orders that haven't been matched ).  
18.1.2. Broker's matched orders.  
18.2. Key prices. System should be able to list key prices in every stock order books.  
18.2.1. Order book key prices  
18.2.1.1. Buy price  
18.2.1.2. Ask price  
18.2.1.3. Last matched price and its traded share volume  
18.3. Order book lists  
18.3.1. Buy list. A descending price ordered list with all buying orders in an stock order book.  
18.3.2. Sell list. An ascending price ordered list with all sell orders in an stock order book.  
