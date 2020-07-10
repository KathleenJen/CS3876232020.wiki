In this project, first we reverse engineered an ERD from a schema of relations. The schema has three relations named Product, Stock, and Depot. The relations and their attributes are shown in the image below. 
![Schema Product](https://user-images.githubusercontent.com/49496260/87174992-01df6a00-c2a6-11ea-8248-15818b06b43f.png)
The ERD that we created was based off of this schema. The Product entity has the primary key #prod and the attributes pname and price. The Stocked relationship has the attribute quantity. Finally, the Depot entity has the primary key #dep and the attributes addr and volume. This ERD can be translated to a relational schema that corresponds to the one shown above. An image of the reverse engineered ERD is shown below.   
![20200709_172356 (2)](https://user-images.githubusercontent.com/49496260/87095077-16702380-c20e-11ea-9629-36454b6e3018.jpg)
Then, we were instructed to delete a product p1 from the tables Stock and Product.  
This is a Java project that interacts with a local postgres database
There is a init condition when set to true will (1) Create a database titled "final_proj_table" (2) Creates tables for product, depot, and stock (3) Non-acid population of those three tables. Setting init to false will not execute these functions.
The function acid_transaction takes a SQL command as a parameter and executes it in an atomic way 