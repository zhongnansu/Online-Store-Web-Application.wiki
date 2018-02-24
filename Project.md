## Problem Statement
Nowadays, the retail industry is dominated by magnates like Walmart and Amazon, leaving very limited market share for small businesses. Even though retailers can put their commodities on Amazon as suppliers, it helps little to build reputation for themselves. For customers, they receive less personalized service from large retailers.

## Proposed Solution
We want to build an online platform for sellers to have their own stores to display their own products. For customers, they can easily make orders and get help from customer service timely. 

### Human Users
* **Sellers** can received orders from buyers, choose goods they want to put on the shelf, get message from customer service to get feedback.
* **Buyers** can choose what they want to buy, make orders to sellers, leave message to customer service.
* **Customer Service** can receive messages from buyers and sellers, as well as leave messages to sellers and buyers, interfere with order status when necessary. 
### Domain Objects
* **Message** can be sent and received from any two users.
* **Product** is chosen from Storage. Product becomes item on the buyer side.
* **Order** contains item that chosen by buyers. Order contains product information on the seller side.
* **Item** is a product. Item is contained within an order.
### Usage of API
The Best Buy Product API provides a simple, REST-based interface for their entire product catalog, past and present. This includes pricing, availability, specifications, descriptions, and images. Most product information is updated near real-time, including product pricing. We intend to integrate this API in out program to query the product information and provide them for seller to choose as goods in their own store. Their will be a index page for a list of goods and a show page for detailed information.




