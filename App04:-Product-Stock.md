# App04: Product Stock Control
## Description
The applications is used to keep track of the quantity of a set of products that are bought and sold.  
Each product must contain a name, and id and the quantity currently in stock.
## Requirements
The application must simulate the following features
1. **Add** any number of new products to a stock list
2. Accept **delivery** various quantities of existing products
3. **Sell** quantities of products from stock
4. **Rename** a product from the stock list based on ID
5. **Remove** a product from the stock list based on ID
6. **Print** a list of all products and their stock levels   
7. **Print** a list of products based on part of the product name
8. **Print** a list of products whose stock levels are low

The program must use an **ArrayList<Product>** so that there is no limit to how many products can be added to stock.
There must also be a class (StockDemo) whose sole purpose is to demonstrate that the application can meet these requirements.  
For testing purposes at add 10 products, deliver 10 products and sell least 10 products in the stock list.  Make sure that errors messages will be displayed if a user tries to sell more of a product than is in stock or if they try to find a product that does not exists.

## Design
![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App04-classes.jpg)
![StockManager Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockManager%20Class%201.png)
![StockManager Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockManager%20Class%202.png)
![StockManager Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockManager%20Class%203.png)
![StockManager Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockManager%20Class%204.png)
![StockManager Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockManager%20Class%205.png)
![StockDemo Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockDemo%20Class%201.png)
![StockDemo Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Product%20Stock/StockDemo%20Class%202.png)
## Testing
[Testing Of Stock Demo](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/products/StockDemo%20Testing)
[Testing of Low Stock Searching](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/products/Low%20Stock%20Testing)
## Evaluation
By using loops, it makes it very simple to look through the whole product list without doing it manually.
Stock can easily be added with the product manager, as well as deleted and renamed.
Deliveries can be accepted, and there is no stock limits.
>