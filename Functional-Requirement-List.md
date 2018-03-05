1. An instance of an order book is created for each stock that is traded.
2. Orders are first numbered and time-stamped on receipt and then immediately processed for potential match.
3. Every order has a distinctive order number and a unique time stamp on it.
Order type (buy/sell)  
Order class (market, limit, stop)  
Unit price (i.e., target price for a limit order)  
Number of shares (to be bought or sold)  
Partial fill allowed (for limit orders): 1 = partial fill allowed, 0 = no partial fill  
Expire time (time the order should be active in the market, in minutes)  
4. The best buy order is matched with the best sell order. The best buy order is the one with the highest price and the best sell order is the one with the lowest price.
5. An order may match partially with another order resulting in multiple trades.
6. Orders are stored in price-time priority in the following sequence:  
   * Best Price
   * Within Price, by time priority.  
 Price priority means that if two orders are entered into the system, the order having the best price gets the higher priority. Time priority means if two orders having the same price are entered, the order that is entered first gets the higher priority. 
7. Members can proactively enter orders in the system, which will be displayed in the system till the full quantity is matched by one or more of counter-orders and result into trade(s) or is cancelled by the member.
8. Alternatively, members may be reactive and put in orders that match with existing orders in the system.
9. Order Time Conditions  
 9.1 DAY - A Day order, as the name suggests, is an order which is valid for the day on which it is entered. If the order is not matched during the day, the order gets cancelled automatically at the end of the trading day.  
 9.2 GTC - A Good Till Cancelled (GTC) order is an order that remains in the system until it is cancelled by the Trading Member. It will therefore be able to span trading days if it does not get matched. The maximum number of days a GTC order can remain in the system is notified by the Exchange from time to time.  
 9.3 GTD - A Good Till Days/Date (GTD) order allows the Trading Member to specify the days/date up to which the order should stay in the system. At the end of this period the order will get flushed from the system. Each day/date counted is a calendar day and inclusive of holidays. The days/date counted are inclusive of the day/date on which the order is placed. The maximum number of days a GTD order can remain in the system is notified by the Exchange from time to time.  
 9.4 IOC - An Immediate or Cancel (IOC) order allows a Trading Member to buy or sell a security as soon as the order is released into the market, failing which the order will be removed from the market. Partial match is possible for the order, and the unmatched portion of the order is cancelled immediately.  
10. Order Price Conditions  
 10.1 Limit Price/Order – An order that allows the price to be specified while entering the order into the system.  
 10.2 Market Price/Order – An order to buy or sell securities at the best price obtainable at the time of entering the order.  
 10.3 Stop Loss (SL) Price/Order – The one that allows the Trading Member to place an order which gets activated only when the market price of the relevant security reaches or crosses a threshold price. Until then the order does not enter the market.  
11. Order Quantity Conditions  
 11.1. Disclosed Quantity (DQ)- An order with a DQ condition allows the Trading Member to disclose only a part of the order quantity to the market. For example, an order of 1000 with a disclosed quantity condition of 200 will mean that 200 is displayed to the market at a time. After this is traded, another 200 is automatically released and so on till the full order is executed. The Exchange may set a minimum disclosed quantity criteria from time to time.  
 11.2. MF - Minimum Fill (MF) orders allow the Trading Member to specify the minimum quantity by which an order should be filled. For example, an order of 1000 units with minimum fill 200 will require that each trade be for at least 200 units. In other words there will be a maximum of 5 trades of 200 each or a single trade of 1000. The Exchange may lay down norms of MF from time to time.  
 11.3. AON - All or None orders allow a Trading Member to impose the condition that only the full order should be matched against. This may be by way of multiple trades. If the full order is not matched it will stay in the books till matched or cancelled.  

12 The model matching engine supports the following order queues:

Cancel order queue
Market order queues

Buy
Sell
Limit order queue

Buy
Sell
Stop order queue

Buy
Sell
Orders are processed in the order listed above. Cancel orders are processed first, followed by market order, limit orders and stop order.

This section discusses the rules used by the order matching engine to execute order. These rules are derived from several sources, including.

Orders may be partially filled or not filled at all (in the case of a limit order).
After cancel orders, market orders are given the highest priority and will execute immediately when an opposite order exists in the market. Market orders may be partially filled, at different prices.
An attempt is always made to match a buy order first, against existing sell orders.
Limit orders are sorted:

Buy orders are sorted in descending order by their bid price and ascending order by time stamp for orders that have the same price. Orders with the highest bid (buy) price are kept at the top of the queue and will be executed first. For equal priced bids, the order that arrives first is executed first.
Sell orders are sorted in ascending order by their ask price, and like buy orders, by ascending order by time stamp for orders with the same price. Orders with the lowest sell (ask) prices will be sold first. For orders with the same ask price, the order that arrives first will be sold first.
When an order completes, either because it is filled, canceled or expires, a status message is returned to the agent that submitted the order