## Problem Statement
Nowadays, the retail industry is dominated by magnates like Walmart and Amazon, leaving very limited market share for small businesses. Even though retailers can put their commodities on Amazon as suppliers, it helps little to build reputation for themselves. For customers, they receive less personalized service from large retailers.

## Proposed Solution
We want to build an online platform for sellers to manage their own bookstores to display specific products. For customers, they can easily choose the book they want and place orders. Also, buyers could get help from customer service timely. 

### Human Users
* **Sellers** can received orders from buyers, choose goods they want to put on the shelf, get message from customer service to get feedback.
* **Buyers** can choose what they want to buy, place orders to sellers, leave message to customer service.
* **Customer Service** can receive messages from buyers. To help buyers, they can check the order information.
### Domain Objects
* **Message** can be sent and received from buyer and customer service.
* **Book** is chosen from Storage. Product becomes item on the buyer side.
* **Order** contains item that chosen by buyers. Order contains product information on the seller side.
* **Item** is a product. Item is contained within an order.
### Usage of API
When seller upload an image, the cloudinary API could store the image on cloud and return a url(String) store in database. 




