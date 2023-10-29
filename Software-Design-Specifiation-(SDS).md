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

Class Diagram outlines the relationships and interaction between the classes of the system. For our project, we used file names similar to entity relationships instead of fixed classes. Since each file serves a specific function or acts as a class. 


## Sequence Diagram 

Sequence Diagram shows the interaction of actors and system functions in a sequential manner to understand how and in what order the different parts of a system should behave. There will be 16 Sequence Diagrams. 


## Expanded Use Cases 

Expanded Use Cases describe the use cases in a much more detailed manner such as by including the response if an exception occurs, what are the pre-conditions/requirements to be met for a function to work and what are the post-conditions that should happen or may happen after the function is carried out successfully or unsuccessfully. There will be 16 Expanded Use Cases.


# Design Pattern

MVC or Model-View-Controller Design Pattern will be used. For each feature/site page, a named folder will be created where each folder will contain a model file, a controller file, and a view file. Sites with less function and database handling where both are done in a single logic can be added to either model or controller. View will contain visual elements like HTML and CSS, Model will contain database handling, Controller will contain database functionalities and/or business logic that gives a page its functionalities.

Folder structure example:
shop3/search/

           search_view.php

           search_controller.php

           search_model.php

***


# Class Diagram 

![Class Diagram_page-0001](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/3867bc7b-19e4-420a-a3b2-a5afe7b7a852)


***

***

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


## Sequence #5

***

### Obtain detailed view of product

![Sequence 5](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/7a107b24-97d6-4ccb-b546-c7e858ae977f)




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
### Check Cart Details

![8](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/608b7cb7-3a26-4729-9795-64586b3ade18)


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

![12](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/f294ab3a-28e6-4f17-a8d4-f370bc3310b4)


## Sequence #13

***
### Add New Product from Admin Panel

![image](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/aa485b84-2cfd-4f2d-9c06-aa96c640edb5)


## Sequence #14

***
### Update Product Details from Admin Panel

![14](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/cfbe1ad5-69ae-45eb-8e4c-d601ae95a8b1)


## Sequence #15

***
### Remove Product from Admin Panel

![15](https://github.com/Rakib-Hasan-2011055/CSE327.8_Project_Group_3/assets/62341446/d9f1d1d1-04a4-4b17-97f2-6673c3ed0988)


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

Post-condition:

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

##  Use Case: 6

Actor: User

Description: This use case allows the user to add products to their shopping cart from the product details page.

Description :

1. The user navigates to the product details page.
2. The user views the product details.
3. The user clicks the "Add to Cart" button.
4. The system checks if the product is available:
5. If the product is unavailable (exception 1), display an error message.

If the product is available, proceed to the next step.

The system checks if the user is logged in:

6. If the user is not logged in (exception 2), display a message prompting the user to log in or create an account.
If the user is logged in, proceed to the next step.The system adds the product to the user's shopping cart.

7. The system updates the cart icon to display the updated count of items in the cart.
8. The system displays a notification confirming the addition of the product to the cart.

Exceptions:

Product Unavailability:

1. If the product is not available (e.g., out of stock or discontinued), the user cannot add it to the cart.
2. If the user is not logged in, they cannot add products to the cart.
3. In case of technical issues, such as server errors or network problems, the user may not be able to add 

Pre-Conditions:

1. The user is logged in.
2. The user is on the product details page.
3. The product is available for purchase.

Post-Conditions:

1. The product is added to the user's shopping cart.
2. The cart icon displays the updated count of items in the cart.
3. A notification confirms the addition of the product to the cart.

## Use Case: 7

Use Case Name: Remove Products from Shopping Cart

Actor: User
Description :

1. The user navigates to the shopping cart view.
2. The user views the products in their shopping cart.
3. For each product in the cart, the user can see a "Remove" button.
4. The user clicks the "Remove" button next to the product they want to remove.
5. The system checks if the shopping cart is empty:

6. If the shopping cart is empty (exception 1), display a message indicating that the cart is empty, and there are no products to remove.
If the cart is not empty, proceed to the next step.
The system removes the selected product from the user's shopping cart.

7. The system updates the cart's total cost based on the remaining products in the cart.
8. The system displays a notification confirming the removal of the product from the cart.

Exceptions:

1. Description: If the user's shopping cart is empty, there are no products to remove.
2. Description: In case of technical issues, such as server errors or network problems, the user may not be able to remove products from the cart.

Pre-Conditions:

1. The user is logged in.
2. The user has items in their shopping cart.

Post-Conditions:

1. The selected product is removed from the user's shopping cart.
2. The cart's total cost is updated accordingly.
3. A notification confirms the removal of the product from the cart.

## Use Case 8:

Use Case Name: View Shopping Cart

Actor: User

Description:
1. The user is on any page of the website.
2.The user wants to view their shopping cart, so they initiate the action to access the cart page (e.g., by clicking on a cart icon in the navigation bar).
3. The system checks if the user is logged in:
4. If the user is not logged in, redirect them to the login or registration page and prompt them to log in or create an account.
If the user is logged in, proceed to the next step.
The system checks if the shopping cart is empty:

5. If the shopping cart is empty (exception 1), display a message indicating that the cart is empty, and there are no products to display.
If the cart is not empty, proceed to the next step.
The system displays the shopping cart page, listing the added products, including their names, quantities, and individual costs.

6. The system calculates and prominently displays the total cost of all items in the cart.

Exceptions:

1. Description: If the user's shopping cart is empty, there are no products to display.
2. Description: In case of technical issues, such as server errors or network problems, the user may not be able to access the shopping cart page.

Pre-Conditions:

1. The user is logged in.

Post-Conditions:

1. The user can view the shopping cart page.
2. The shopping cart page displays a list of added products, including their names, quantities, and individual costs.
3. The total cost of all items in the cart is prominently displayed.

## Use Case 9:

Use Case Name: Checkout Process

Actor: User

Description:

1. The user is on the cart page.
2. The user clicks the "Proceed to Checkout" button.
3. The system checks if the user is logged in:
4. If the user is not logged in, redirect them to the login or registration page and prompt them to log in or create an account.
If the user is logged in, proceed to the next step.
The system checks if the shopping cart is empty:

5. If the shopping cart is empty (exception 1), display a message indicating that the cart is empty, and there are no items to proceed to checkout.
If the cart is not empty, proceed to the next step.
The system guides the user through the checkout process, which includes the following steps:
a. Entering shipping information.
b. Selecting a shipping method.
c. Providing payment details.

6. After entering payment details, the user reviews their order summary.
7. The user confirms the purchase by clicking a "Confirm Order" button.
8. The system processes the payment and checks if the payment is successful:
9. If the payment is successful, proceed to the next step.
If the payment is declined (exception 3), display a message to the user, and the order is not confirmed.
The system generates an order confirmation email and sends it to the user's registered email address

Exceptions:

1. Description: If the user's shopping cart is empty, there are no items to proceed to checkout.
2. Description: In case of technical issues, such as server errors or network problems, the user may not be able to proceed with the checkout process.
3. Description: If the user's payment is declined during the checkout process, the order cannot be confirmed.

Pre-Conditions:

1. The user is logged in.
2. The user has items in their shopping cart.
3. The user is on the cart page.

Post-Conditions:

1. The user successfully completes the checkout process.
2. The user receives an order confirmation email.

## Use Case 10:

Use Case Name: Choose Payment Method

Actor: User

Description:

1. The user is in the checkout process and reaches the payment step.
2. The system checks if there are any payment methods available:
3. If no payment methods are available (exception 1), display a message indicating that no payment methods are available, and the user cannot proceed with payment.
If payment methods are available, proceed to the next step.
The user is presented with multiple payment options (e.g., credit card, PayPal) and can select a preferred payment method.

4. The user provides the necessary information for the selected payment method.
5. The system securely processes the payment using encryption and authentication.
6. The system checks if the payment is successful:
7. If the payment is successful, proceed to the next step.
If the payment is declined (exception 3), display a message to the user, and the order is not confirmed.
After successful payment, the user is redirected to an order confirmation page

Exceptions:

1. Description: If there are no payment methods available during the checkout process, the user cannot proceed with payment.
2. Description: In case of technical issues, such as server errors or network problems, the user may not be able to choose a payment method or complete the payment.
3. Description: If the user's selected payment method results in a declined payment, the order cannot be confirmed.

Pre-Conditions:

1. The user is logged in.
2. The user is in the checkout process and has reached the payment step.
3. The user has items in their shopping cart.

Post-Conditions:

1. The user successfully selects a payment method.
2. The payment is securely processed.
3. After successful payment, the user is redirected to an order confirmation page.

## Use Case 11:

Use Case Name: Access Order History

Actor: User 

Description: 

1. The user is logged in and wants to access their order history.
2. The user navigates to their profile or a designated "Order History" section.
3. The system checks if the user has placed orders in the past:
4. If the user has no order history (exception 1), display a message indicating that there is no order history to display.
If the user has placed orders, proceed to the next step.
The system displays the order history page, listing the user's previous orders. Each order is represented with details such as order number, date, status, and total cost.

5. The user can click on a specific order to view its details.
6. The system displays the order details, including product names, quantities, and individual costs.

Exceptions:

1. If the user has not placed any orders in the past, there will be no order history to display.
2. In case of technical issues, such as server errors or network problems, the user may not be able to access their order history.

Pre-Conditions:

1. The user is logged in.
2. The user has placed orders in the past.

Post-Conditions:

1. The user successfully accesses their order history.
2. The order history page displays a list of the user's previous orders.
3. Clicking on an order displays its details, including product names, quantities, and individual costs.

## Use Case 12: 

Use Case Name: Provide Product Reviews and Ratings

Actor: User

Description: 

1. The user is on the product details page and wants to provide a review and rating for the product.
2. The user scrolls to the review section on the product details page.
3. The system checks if the user has purchased the product:
4. If the user has not purchased the product (exception 1), display a message indicating that they cannot review a product they haven't purchased.If the user has purchased the product, proceed to the next step.
The system provides a form for the user to write a review and rate the product.

5. The user writes a review, rates the product (e.g., with stars), and submits their feedback.
6
7. The system displays the submitted review on the product's page, along with the user's username, date of submission, and rating.
8. The user receives a confirmation message indicating that their review has been successfully submitted.

Exceptions:

1. If the user has not purchased the product they want to review, they cannot submit a review.
2. In case of technical issues, such as server errors or network problems, the user may not be able to submit a review.

Pre-Conditions:

1. The user is logged in.
2. The user has purchased the product they want to review.
3. The user is on the product details page.

Post-Conditions:

1. The user successfully submits a review and rating for the product.
2. The submitted review is visible to other users on the product's page.
3. The user receives a confirmation message upon successful submission.

## Use Case 13:

Use Case Name: Add New Electronic Products

Actor: Administrator

Description: 

1. The administrator logs into the admin panel.
2. The administrator navigates to the dedicated "Add Product" section within the admin panel.
3. The system presents a form with fields for entering product details, including:
a. Product name
b. Description
c. Category
d. Images (upload or specify image URLs)
e. Specifications
f. Price

4. The administrator enters the required product information into the form.
5. The system validates the provided information to ensure completeness and correctness:
6. If there are validation errors (exception 1), the system displays error messages and highlights the problematic fields for correction.
If there are no validation errors, proceed to the next step.
The administrator submits the product details.

7. The system adds the new electronic product to the website's product catalog.
8. The system ensures that the new product is immediately visible on the user side, making it accessible to users browsing the website.

Exceptions:

1. If the administrator provides incomplete or invalid information while adding a product, such as missing product details or an incorrect price format, the system cannot proceed.
2. In case of technical issues, such as server errors or database problems, the system may not be able to add the new product.

Pre-Conditions:

1. The administrator is logged into the admin panel.
2. The admin has access to the "Add Product" section in the admin panel.

Post-Conditions:

1. A new electronic product is successfully added to the website and is immediately visible to users.

## Use Case 14:

Use Case Name: Update Existing Product Information

Actor: Administrator

Description:

1. The administrator logs into the admin panel.
2. The administrator navigates to the product management section within the admin panel, which provides options for updating product information.
3. The system displays a list of existing products that can be edited.
4. The administrator selects the product they wish to update.
5. The system presents a form or interface with fields for editing the product's information, including:
a. Product name
b. Description
c. Price
d. Availability Status

6. The administrator modifies the relevant product details.
7. The system validates the provided information to ensure completeness and correctness:
8. If there are validation errors (exception 1), the system displays error messages and highlights the problematic fields for correction.
If there are no validation errors, proceed to the next step.

9. The administrator submits the updated product information.
10. The system applies the changes to the selected product in the website's product catalog.
11. The system ensures that the updated product information is immediately reflected on the user side, making it accessible to users browsing the website

Exceptions:

1. If the administrator provides incomplete or invalid information while updating a product, such as missing details or an incorrect price format, the system cannot proceed.
2. Description: In case of technical issues, such as server errors or database problems, the system may not be able to update the product information.

Pre-Conditions:

1. The administrator is logged into the admin panel.
2. The admin has access to the product management section within the admin panel.

Post-Conditions:

1. The product's information is successfully updated.
2. The updated product details are immediately reflected on the user side.


## Use Case 15: 

Use Case Name: Remove Products from Website

Actor: Administrator

Description: 

1. The administrator logs into the admin panel.
2. The administrator navigates to the product management section within the admin panel, where a list of products is available for management.
3. The system displays a list of existing products, each accompanied by a "Remove" button.
4. The administrator selects the product they wish to remove by clicking the "Remove" button next to it.
5. The system prompts the administrator for confirmation before proceeding with the deletion of the product.
6. The administrator can choose to confirm the removal or cancel the operation:
7. If the administrator cancels the confirmation (exception 1), no action is taken, and the product remains on the website.
If the administrator confirms the removal, proceed to the next step.
The system removes the selected product from the website's product catalog.

8. The system ensures that the removed product is no longer visible to users, making it inaccessible when users browse the website.

Exceptions:

1. If the administrator decides to cancel the confirmation prompt and does not proceed with the removal, the product should not be deleted.
2. In case of technical issues, such as server errors or database problems, the system may not be able to complete the product removal process.

Pre-Conditions:

1. The administrator is logged into the admin panel.
2. The admin has access to the product management section within the admin panel.
3. There are products listed on the website that the administrator wants to remove.

Post-Conditions:

The selected product is successfully removed from the website and is no longer visible to users.

## Use Case 16:

Use Case Name: Generate Sales Reports and Analytics

Actor: Administrator

Description: 

1. The administrator logs into the admin panel.
2. The administrator navigates to the dedicated "Reports" section within the admin panel, where options for generating sales reports and analytics are available.
3. The system provides a user-friendly interface for the administrator to specify the parameters of the report:
4. Select the time period (e.g., specific dates or a date range).
Choose product categories or leave it blank for an overall report.
Select the desired format for the report export (e.g., PDF or CSV).
The administrator configures the report parameters according to their requirements.

5. The system generates the sales report based on the specified parameters, including:
6. Total revenue for the selected time period.
Total number of orders for the selected time period. A breakdown of sales by product categories for the selected time period. The system displays the generated report and analytics in a user-friendly format within the admin panel.

7. The administrator has the option to export the report in common formats (e.g., PDF or CSV) for further analysis or sharing.

Exceptions:

1. If there is no sales data available for the selected time period or category, the system cannot generate a report.
2. Description: In case of technical issues, such as server errors or data retrieval problems, the system may not be able to generate the requested report.

Pre-Conditions:

1. The administrator is logged into the admin panel.
2. The admin has access to the dedicated "Reports" section within the admin panel.
3. There is sales data available for analysis.

Post-Conditions:

1. The system generates and displays the requested sales report and analytics.
2. The administrator can export the reports in common formats (e.g., PDF or CSV) for further analysis and sharing.

