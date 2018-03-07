1. Order Structure  
1.1. Order Id.  
1.2. Time-stamped on receipt.  
1.3. User Id.  
1.4. Stock tag.  
1.6. Order type (buy/sell).  
1.7. Order class (market, limit, stop).  
1.8. Unit price (i.e., target price for a limit order).  
1.9. Number of shares (to be bought or sold).  
1.10. Partial fill allowed (for limit orders): 1 = partial fill allowed, 0 = no partial fill.  
1.11. Expire time (time the order should be active in the market, in minutes).

2. Acknowledgments Structure  
2.1. ACK Id.  
2.2. Time stamp (time the ACK is issued).   
2.3. Order Id.  
2.4. User Id.  
2.5. Order status (e.g., order accepted, error, etc...).  

3.  Order Result Structure.  
3.1. OR Id.  
3.2. Time stamp (time the OR is issued).  
3.3. Order ID.  
3.4. User ID.  
3.5. Order status: filled, expired, canceled.  
3.6. Number of fills. {number of shares, fill price}.  

4. OrderBook Structure  
4.1. BuyQueue  
4.2. SellQueue  
4.3. MatchedQueue  

5. Pair  
5.1. BuyOrder  
5.2. SellOrder  
5.3. Timestamp  