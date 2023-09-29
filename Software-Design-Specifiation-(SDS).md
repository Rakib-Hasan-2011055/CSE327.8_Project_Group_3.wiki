#  Software Design Specification for  Electronics-based E-commerce Website

 **Prepared by**

Mahirul Alam Chowdhury (2013445042)

Md. Rakib Hasan Bhuiyan (2011055642)

Fardin Alam Onon (2031795642)

Al Araf Ashrafee (1931269042)

Istiaq Mahmud Khan (181233004

***

_****North South University****_

_****Software Engineering (CSE 327)****_

_****24 September 2023****_

***
***

## Introduction 

For our E-commerce website, we have created 16 user stories mostly associated with customer end and a few for the administrator. Following this user stories, several diagrams were drawn and included in this SDS report to help in designing the solution with the most efficiency and closeness to user goals. 

Diagrams include:

* Use-Case Diagram
* Sequence Diagram
* Class Diagram
* Expanded Use Cases

## Use-Case Diagram 

The Use-Case Diagram acts as the blueprint for understanding the interaction of actors with the system’s many functions and the interaction of functions with each other. It defines conditions, must-have relationships, optional relationships, etc. 


## Class Diagram 

Class Diagram outlines the relationships and interaction between the classes of the system. For our project, we used file names similar to an entity relationships instead of fixed classes. Since each file serves a specific function or acts as a class. 


## Sequence Diagram 

Sequence Diagram shows the interaction of actors and system functions in a sequential manner to understand how and in what order the different parts of a system should behave. There will be 16 Sequence Diagrams. 


## Expanded Use Cases 

Expanded Use Cases describe the use cases in a much more detailed manner such as by including the response if an exception occurs, what are the pre-conditions/requirements to be met for a function to work and what are the post-conditions that should happen or may happen after the function is carried out successfully or unsuccessfully. There will be 16 Expanded Use Cases.


# Use-Case Diagram 

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/5af1ce3e-59c7-4457-90ec-eaad6a76a89b)

***

***

# Sequence Diagrams

## Sequence #3

***

### Browse products and categories

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/3d25a81e-77e4-404b-8c9d-853434b4d953)

## Sequence #4

***

### Search for products

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/f5b2b393-911d-42ad-80f7-4cbdbe10b5db)

## Sequence #6

***

### Add products to shopping cart

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/d38d385f-6348-4068-be8d-66818de4c653)

## Sequence #7

***
### Remove products from shopping cart

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/16657c39-e33b-4977-b553-f31b9f0dca11)

## Sequence #8

***
Check Cart details

![8](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/0ae5c359-afa4-46a9-895d-517b762313b7)



## Sequence #9

***
### Checkout process

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/b6f8d9d6-bc66-4cdd-bb7c-d5831bdf2347)


## Sequence #10

***
### Select payment method

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/59699e65-1fd0-43da-a5e8-71f1cf7d21b9)


## Sequence #11

***
### Check order history

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/3f2e7989-4b93-466e-9d0a-dfe08fd264b1)


## Sequence #12

***
### Add Reviews and Ratings

![12](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/f78f2f0e-9c6e-4b6c-8c0c-e817eca21e66)




## Sequence #13

***
### Add new product from Admin panel

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/aa485b84-2cfd-4f2d-9c06-aa96c640edb5)

***

***


# Expanded Use cases

## Use Case #1

Use case name: Create an account on the website.

Actor: User

Description: 

1.	Access the registration page from the homepage.
2.	Input full name, email address, and password.
3.	Check if the email address is valid.
4.	Check if the email address is already registered to another account.
5.	Store new account information in the database.

Exception: 

1.	Registration page not found.
2.	No connection to the database.

Pre-condition:

1.	URL of the registration page from the web browser.
2.	Database connection to the registration page.

Post condition:

1.	Successfully registered: Send a confirmation email to the user’s address. Redirect to the homepage.
2.	Invalid email address or address already registered to an account: Send a message showing the reason and prompt to re-enter the email address. 
3.	Exception: Database cannot be updated or not redirected to the homepage.


## Use Case #2

Use Case Name: Log in to the Website

Actor: User, Admin

Description:

1.	Access the Login page from the homepage
2.	Enter your email address and password
3.	Check if the email address is valid
4.	Verify user credentials
5.	Grant Access to the User or Admin (to the admin panel)

Exceptions:

1.	Login Page Not Found
2.	No connection to the Database

Pre-conditions:

1.	The user has a web browser and has entered the URL of the login page.
2.	The system has a valid and active database connection for user authentication.

Post Conditions:

1.	Successfully Logged In: Upon successful login, the system redirects the user to their account dashboard or a designated landing page for logged- 
        in users.
2.	Invalid Credentials: If the entered email address or password is invalid or does not match any existing account, the system sends an error 
         message indicating the reason. The user is prompted to re-enter their email address and password to correct any errors.
3.	Exception: Database Cannot Be Accessed or Page Not Found.


## Use Case #3

Use Case Name: Browse products from the website

Actor: User

Description:

1.	Browse a list of product categories from the homepage.
2.	Click on a category to see its listed products.
3.	Click on a product to display its details and price.
4.	Add the product to the shopping cart.

Exceptions:

1.	No categories or products are listed on the website.
2.	No connection to the Database of products.

Pre-conditions:

1.	The user has a web browser and has entered the URL of the homepage.
2.	The system has a valid and active database connection for products with categories.

Post Conditions:

1.	Categories: All products should be listed under a category that users can browse through. 
2.	Product details: Every product has a thumbnail image, product title, description, and price.
3.	Database connection: All products have an entry in the database with their details and quantity.
4.	Exception: Incomplete or uncategorized product details.



## Use Case #4

Use Case Name: Search for a product on the website

Actor: User

Description:

1.	Access the search bar that is located on the top of each page.
2.	Enter keywords associated with a product to search.
3.	Search results show a list of products that match the keywords.
4.	Clicking on a product from the list displays its details and price.

Exceptions:

1.	No products match the keywords that were entered to search.
2.	Search function cannot match existing products from keywords.

Pre-conditions:

1.	The user knows what types of products are available on the website.
2.	The system can access the database to find listed products with associated keywords.

Post Conditions:

1.	The website displays all products that match the keywords.
2.	The search results are intractable, by clicking on a result it redirects to the product details page.
3.	Exception: “No available products match the keywords” The website should show this message in a case where entered keywords do not match with any 
        product in the database.  

## Use Case #5

Use Case Name: View product details

Actor: User

Description:

1.	Clicking on a product from the listed ones displays its details and price.
2.	The details contain a thumbnail image, product description, and price.
3.	The available quantity and customer reviews are also displayed to the user.
4.	There is an option to add the product to a shopping cart.

Exceptions:

1.	Product details page not found.
2.	Incomplete product details or no connection to the database.

Pre-conditions:

1.	The website can redirect to the product details page when the user clicks on a listed product.

Postconditions:

1.	All information about a product is displayed on the page.
2.	Real-time information about the available quantity can be seen by the users.
3.	Exception: The available quantity of a product is 0. The user can still see the product display page, but cannot add the product to the shopping 
        cart.
