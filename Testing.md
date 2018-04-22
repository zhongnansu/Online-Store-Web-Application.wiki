
## Use Case 1
### Test a user related to another user
1. User logs in as buyer(Sugar/p).
2. Buyer clicks on "Books > > Customer Service", leave a message to customer service.
3. Buyer clicks on "LOGOUT".

***
## Use Case 2
### Test a user searches for list of domain objects 
1. User logs in as buyer(Sugar/p).
2. Buyer uses the search bar to search book with title.

***
## Use Case 3
### Test a user views details of a particular domain object listed in the search results
1. User logs in as buyer(Sugar/p).
2. Buyer uses the search bar to search book with title.
3. Buyer clicks on book which is chose.

***
## Use Case 4
### Test a user views all domain objects related to the user
1. User logs in as buyer(Sugar/p).
2. Buyer clicks on "Books > > Browse", view all books in bookstore.
3. Buyer clicks on book to view details of this book.
4. Buyer clicks on "Add to cart".
5. Buyer clicks on "shopping cart" to view all items in cart.
6. Buyer clicks on "check out".
7. Buyer chooses the shipping method and clicks on "place your order".
8. Buyer clicks on "LOGOUT".
9. Admin logs in as seller(admin/admin)
10. Seller clicks on "Books > > View Orders" to view all the orders placed by buyer.
11. Admin clicks on "Sign out".
12. User logs in as customer service(service/service).
13. Customer Service clicks on "Service > > View Order" to view all the orders placed by buyer.

***
## Use Case 5
### Test a user views all other users related to the user
1. User logs in as customer service(service/service).
2. Customer Service clicks on "Service > > MessageBox" to view all the messages left by all buyers.

***
## Use Case 6
### Test a user related to a domain object
1. User logs in as buyer(Sugar/p).
2. Buyer clicks on "Books > > Browse", view all books in bookstore.
3. Buyer clicks on book to view details of this book.
4. Buyer clicks on "Add to cart".
5. Buyer clicks on "shopping cart" to view all items in cart.
6. Buyer clicks on "check out".
7. Buyer chooses the shipping method and clicks on "place your order".
8. Buyer clicks on "LOGOUT".
9. Admin logs in as seller(admin/admin)
10. Seller clicks on "Books > > Add a new book" to set book's title, price, add description and upload image.

*** 
## Use Case 7
### Test a domain object related to another domain object
1. User logs in as buyer(Sugar/p).
2. Buyer clicks on "Books > > Browse", view all books in bookstore.
3. Buyer clicks on book to view details of this book.
4. Buyer clicks on "Add to cart".
5. Buyer clicks on "shopping cart" to view all book items in cart.
6. Buyer clicks on "LOGOUT".
7. Admin logs in as seller(admin/admin)
8. Seller clicks on "Books > >  View booklist" to view all books in bookstore. Also seller can delete book item.

***
## Use Case Optional
### Test create account function
1. At the [log in ](http://cs5200spring2018su-env.us-east-2.elasticbeanstalk.com/login#navbar)page, choose create New Account. 
2. Set a username and a valid e-mail and click on "Create new account".
3. You will receive an e-mail with the my profile url and original password.
4. Click on the url you received and reset the password. 