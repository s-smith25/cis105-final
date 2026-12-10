# ORDER TRACKER
This program essentially tracks the number of orders for coffee supplies/items. To run it, simply activate the program after taking an order and see which customer ordered what. If done correctly, it will present the subtotal for the order as well as the average order cost, where to ship said order, and who ordered what.

# Bugs I Found And Fixed
While the program ran somewhat smoothly there were small bugs that ended up taking the orders incorrectly;

1. The loyalty discount for subscribed members was taking issue, making members charge more instead of less.
   I fixed this by changing the formula of the subtotal calculation.

2. The average order value was dividing incorrectly, taking 1 less order in the average.
To fix this, I removed the -1 from the code 'len(orders) - 1', which was causing the errror.

3. The receipts would not process and would instead crash due to a spelling error.
To fix this, I simply fixed a minor oversight in spelling. This would previously raise a KeyError.

4. The low stock report would skip over the last inventory element, the French Press.
To fix this, I simply removed the subtraction from the code that would process the items in the inventory.

Each of these bugs, while small and easy to overlook, was causing the code to process incorrectly.

# What I Changed
In this code, I fixed the variables that were left ambiguous.

I also added a search function that could present who ordered what, and the subtotal for that person's order.
