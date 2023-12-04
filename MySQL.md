[Home](https://github.com/willsephton/devops/wiki/Insert-Team-Name-Here-%E2%80%90-Home) - MySQL connectivity implemented by Will Sephton, Docker Container created by Iona Pitt and Implemented by Will Sephton

Authors
* Iona Pitt
* William Sephton

# Use of MySQL

This application uses two tables to store the information of the users login details, as well as created points of interest for use within the map.

These tables are generated using Spring Boot. The models have been created using swagger.

## Strcture of the tables

The first table is called MapPoint. The structure for each MapPoint can be seen below:
![Layout for MapPoint table](https://github.com/willsephton/devops/assets/91948192/f4c70753-6ec1-49c9-ba5a-889af8312de2)


The second table is called User. 

The structure of this table is as follows: id, addressLine1, addressLine2, city, country, county, houseNumber, mobile, postcode, telephone, enabled, firstName, hashedPassword, secondName, userRole, and username. 


# User Guide

## Using the Database

Database interactions are done through Swagger which is a tool used to create RESTful apis using springboot. 

To access and modify the map point and its points which are defined in "PageController.java" file. The points get created, modified, and deleted through the "/pointsList" endpoint. This shows all the points currently stored in the database.

![/pointList end point](https://github.com/willsephton/devops/assets/91948192/650b7f6a-6f01-4112-acee-26c032ae3409)

To access and modify the User table can be done through the "/register" route. This will allow for a new user to be created.

!["/register" route](https://github.com/willsephton/devops/assets/91948192/61ae8e38-d3b7-454a-ba97-472e2446bbe4)

The default users are:

Admin User - globaladmin - globaladmin
Normal User - user1234 - user1234

Though the passwords have been hashed before they are saved in the database.

A list of the users can be seen at the "/users" route. This is the hub to use the CRUD elements implemented in the "UserAndLoginController.java" file.

![/users end point](https://github.com/willsephton/devops/assets/91948192/5f1957c4-b8d1-4f72-81fe-4bda3e8ddf20)


# Updates to page

2. Will Sephton filled in the pages content
1. Iona Pitt created the page and provided the basic outline of the page's content