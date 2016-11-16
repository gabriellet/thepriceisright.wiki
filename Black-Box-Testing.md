# Equivalence Partitions that we need to test:

### Order Quantity
1. When customer inputs 0 as an order quantity
2. When customer inputs negative numbers as an order quantity
3. When customer inputs very small order quantity, e.g. 1 or 2, we don't split the order but instead sell it in bulk
4. Integer overflow, if customer inputs 99999999999999 or -999999999999, handle overflow errors
5. Strings: Django automatically converts strings into numbers, so entering "abc" as an order quantity is acceptable. Test inputs to handle string errors.

### JSON api responses
1. Test against null api responses: When the exchange simulator fails, it sends us a null string as a JSON response -- Our system needs to handle null api's 


### Outputs
1. Test that child orders are created when sold successfully --> order quantity, price sold need to reflect actual behavior from the exchange simulator e.g. if the simulator returns a JSON object encoding the order details, we need to ensure we decode it accurately and create the appropriate child order accordingly. 
2. Test that child orders are also created when we failed to sell --> Child order should record that it was NOT sold successfully