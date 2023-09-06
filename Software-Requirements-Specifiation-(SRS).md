# Software Requirements Specifications for  Electronics-based E-commerce Website

**Prepared by:**

Mahirul Alam Chowdhury (2013445042)

Md. Nawshan Shariar Nishan (2111578642)

Md. Rakib Hasan Bhuiyan (2011055642)

Fardin Alam Onon (2031795642)

Al Araf Ashrafee (1931269042)

Istiaq Mahmud Khan (1812330042)



***


_****North South University****_

_****Software Engineering (CSE 327)****_

_****22 August 2023****_

***
***

# Revision History

<html>
<body>
<!--StartFragment-->

Revision| Date | Author(s) | Description
-- | -- | -- | -- |
1.0 | Md. Nawshan Shariar Nishan | 22/8/2023 | Added New User Stories
2.0 | Fardin Alam Onon | 22/8/2023 | Added New User Stories
3.0 | Mahirul Alam Chowdhury| 6/9/2023 | Changed context to Electronics, fixed spelling mistakes and misplaced texts


<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>


***
***


# Chapter 1
## Introduction

In the ever-evolving world of technology and its services, the demand for a convenient and immersive online shopping experience has reached new heights. With the world embracing digitalization, everything can and is expected to be accessible from the palm of our hands. Let it be education, food, healthcare, clothing, and eletronic goods. Thus, it is crucial that there are always accessible and user-friendly platforms on phones and computers, by which people can easily fulfill their purchasing needs and demands without ever leaving the comfort of their homes.

## 1.1	Purpose

The proposed “E-Commerce Site for Electronics” addresses this demand for digitalization by providing an online platform where individuals can browse through different electronic products through an intuitive and user-friendly UI and functionalities. Users can easily find their preferred items, discover new products, and compare products of different brands, which is often difficult in physical stores as stores sell limited brands or require an individual to spend hours walking around a market. Thus, saving time and energy.

As it is often seen that people of the older generation face difficulties while using online platforms, the ease of use is kept in mind so that the website can be accessed and operated by people of all ages and backgrounds. This will be achieved through well-thought-out color contrasts, large fonts, simple languages, and minimal interaction needed to reach a successful purchase. Customers can also post reviews on forums allowing potential customers to analyze their decisions better.

Furthermore, the website will also have an admin side with ease of use and simplicity in mind, here the admin of the website can easily add, remove, update, and manage products.

## 1.2	Intended Audience

•	Development Team

•	Testers

•	Marketing Department

•	Project Manager

•	Designers

•	Business Stakeholders

•	Customer Representatives

## 1.3	Intended Use

**Development Team:**

Developers will use the SRS as a blueprint to build the website and implement the features by reading through the guidance given for features, functions, technical requirements, and user stories.

**Testers:**

The Quality Assurance and Testing team will follow the SRS to design test cases to ensure that all features of the website are tested for errors, bugs, and exceptions that may arise while performing their intended goals.

**Marketing Department**

The marketing department will use the SRS to gain insights into the website's features and functionalities, allowing them to strategize their promotional efforts and campaigns effectively. 

**Project Manager:**

The Project Manager will use the SRS to allocate resources, plan development phases and timelines, and monitor development progress according to the urgency of each feature.

**Designers:**

Designers may use the SRS to have a better insight into how to develop the UI/UX of the site according to the target customer and market.

**Business Stakeholders:**

Business owners, investors, and the overall business decision teams will use the SRS to ensure the project aligns with the business objectives, budget, and strategies.

**Customer Representatives:**

Customer Representatives and Support may use the SRS to communicate with customers about features the site offers.

## 1.4	Product Scope
The product to be built will be an E-Commerce website that sells exclusively electronic products. The website will have features and functionality that will make it easy to operate for everyone while they browse the store. 

**Benefits of the website:**

•	Users can browse and purchase electronic items from the comfort of their homes, ensuring a seamless shopping experience.

•	Users can compare and select from multiple options to make a better purchase decision according to their budget and preferences.

•	Users can pay for their purchases through secure payment gateways where sensitive information remains private.

•	Users can post their experiences and opinions on forums to help others in making informed decisions.

•	Users have access to a diverse range of electronic goods from around the world, nullifying  geographical limitations and expanding purchasing 
        options.

•	Users can add or remove products from the cart, and select payment methods for a convenient experience.

•	Admins can access an ‘Admin Panel’ to add, remove, monitor, and upgrade inventory.

**Objectives of the website:**

•	Offer a wide range of buying options to allow users to explore and find their perfect technology needs.

•	Provide an easy-to-use website with simple UI/UX to allow everyone to seamlessly use the website for shopping.

**Goals of the website:**

•	By providing a diverse range of electronic products, the website will encourage users to express themselves and experiment with new technologies and innovations.


•	Help users make proper decisions when shopping through comparison of products and reading reviews.

## 1.5	Risk Definition

•	Unstable network connection may disrupt user experience.

•	High number of server requests may be beyond the capacity of the servers.

•	High number of concurrent users may increase traffic and slow down performance.

•	Product quantity from the database may not synchronize with the user-end/front-end, especially in the cart function.


***


# Chapter 2
# Overall Description

A web-based application or website will be built to sell electronic items from a wide range of types. Customers will browse, compare, read reviews, and finally make their preferred purchases.  An admin side will exist to update the database of products and user information.

## 2.1 User Classes and Characteristics

•	Shoppers

o	These are users who are interested in purchasing products and accessories online.

•	Guest Users:

o	These are users who are exploring the website without creating an account.

•	Registered Users:

o	These users have created accounts on the website.

•	Reviewers:

o	Users who want to provide feedback and reviews about products.

•	Admins:

o	Website administrators are responsible for managing the platform.

## 2.2  User Needs

•	Shoppers will need an intuitive interface, easy navigation, clear product information, and a secure payment option.

•	Guest Users will need quick access to product information and the ability to view the website's offerings without committing to registration.

•	Registered Users will need the convenience of saving their personal information and tracking order histories.

•	Reviewers will need a platform to post their reviews on products they’ve used. 

•	Admins will need a tool for managing products and user information. 

## 2.3  Operating Environment

•	Operating System: Any that supports internet browsing.

•	Database: MySQL

•	Platform: CSS, HTML, JavaScript, React, PHP

## 2.4  Constraints

•	The website must be developed using CSS, HTML, and JavaScript for the front end, React as the framework, PHP for the back-end or server-side scripting, and MySQL as a database.

•	The website will be unusable without a network connection.

•	The website must be completed within 4 months.

## 2.5  Assumptions

•	Users can read/write in English.

•	Users have devices that can access web browsers, especially PCs.

•	Users have devices that can access the internet.

•	Users are familiar with internet use and web browsing.

•	Users are familiar with online shopping.


***

 
# Chapter 3
# Requirements

## 3.1 Functional Requirements


**User Stories**

**User Story 1:**

As a new user, I want to create an account on the website so that I can start shopping and manage my orders effectively or enter the admin panel as an admin.

Acceptance Criteria: 

• The user should be able to access the registration page from the homepage.

• The registration form should ask for the user's full name, email address, and password.

• Upon successful registration, the user should receive a confirmation email.

• The user's information should be stored securely in the database.

• The login form should require the admin's username and password.

• Upon successful login, the admin should be redirected to the

**User Story 2:**

As a registered user, I want to log in to my account with my credentials so that I can access my profile, saved information, and previous orders.
Acceptance Criteria: 

• The user should be able to access the login page from the homepage.

• The login form should require the user's email address and password.

• After successful login, the user should be redirected to their profile page.

• If the user enters incorrect credentials, an error message should be displayed.

**User Story 3:**

As a user, I want to easily browse the site so that I can skim through various electronic products, filter them based on categories, and see their details and prices.

Acceptance Criteria: 

• The user should be able to view a list of product categories on the homepage.

• Clicking on a category should display a page with products from that category.

• Each product should have a thumbnail image, name, and price displayed.

• Clicking on a product should lead to its detailed product page.

**User Story 4:**

As a user, I want to search for specific products using keywords so that I can quickly find what I'm looking for.
Acceptance Criteria: 

• The user should see a search bar prominently displayed on every page.

• Entering keywords and clicking "Search" should display a page with search results.

• The search results should show products matching the entered keywords.

• Clicking on a product in the search results should lead to its detailed product page.

**User Story 5:**

As a user, I want to view detailed information so that I can know better about a specific product, including images, specifications, customer reviews, and pricing.

Acceptance Criteria: 

• Clicking on a product should display its detailed product page.

• The detailed product page should show high-resolution images, specifications, and product descriptions.

• User reviews and ratings for the product should be displayed if available.

• The product's price and availability status should be clearly visible.

**User Story 6:**

As a user, I want to add products to my shopping cart so that I can review and purchase them later.

Acceptance Criteria: 

• On the product details page, there should be an "Add to Cart" button.

• Clicking the button should add the product to the user's shopping cart.

• A notification should confirm the addition of the product to the cart.

• The cart icon should show the updated count of items in the cart.

**User Story 7:**

As a user, I want to remove products from my shopping cart so that I have the option to change my mind or modify my order.

Acceptance Criteria: 

• In the shopping cart view, each product should have a "Remove" button.

• Clicking the button should remove the product from the cart.

• The cart's total cost should be updated accordingly.

• A notification should confirm the removal of the product from the cart.

**User Story 8:**

As a user, I want to see the products I've added to my shopping cart so that I can review their quantities, and see the total cost.

Acceptance Criteria: 

• The user should be able to access the shopping cart page from any page.

• The cart page should display a list of added products, including their names, quantities, and individual costs.

• The total cost of all items in the cart should be prominently displayed.


**User Story 9:**

As a user, I want to proceed to the checkout process, enter my shipping and payment details, and confirm my order, so that I can have a smooth and reliable payment procedure.

Acceptance Criteria: 

•  From the cart page, the user should be able to proceed to the checkout process.

• The checkout process should include steps for entering shipping information, selecting a shipping method,   and providing payment details.

• The user should review their order summary before confirming the purchase.

•  After confirming the purchase, the user should receive an order confirmation email.

**User Story 10:**

As a user, I want to choose from various payment methods so that I can securely complete the payment for my order.

Acceptance Criteria: 

• During the checkout process, the user should be presented with multiple payment options.

• The user should be able to select a payment method such as credit card, PayPal, etc.

• The payment process should be secure, using encryption and authentication.

• After successful payment, the user should be redirected to an order confirmation page.


**User Story 11:**

As a user, I want to access my order history so that I can track the status of my orders, view past purchases, and print invoices if needed.

Acceptance Criteria: 

• The user should have an "Order History" section in their profile.

• The order history page should display a list of the user's previous orders.

• Each order should have details such as order number, date, status, and total cost.

• Clicking on an order should display the order details, including product names, quantities, and individual costs.

**User Story 12:**

As a user, I want to provide reviews and ratings for products I've purchased so that I can help other users make informed decisions.

Acceptance Criteria: 

• On the product details page, there should be a section for submitting reviews.

• The user should be able to write a review, rate the product, and submit their feedback.

• Submitted reviews should be visible to other users on the product's page.

• The user should receive a confirmation message upon successful submission of the review.

**User Story 13:**

As a user, I want to redeem points for each purchase, so that, I will receive special discounts on certain purchases.

Acceptance Criteria: :

•	The User can redeem points from each subsequent purchase.

•	The Administrator has to provide and monitor special deals which are redeemable by points.

•	The Administrator has to program how many points are available based on certain algorithms (the number of points is based on the price of purchase etc.)


**User Story 14:**

As an administrator, I want to add new electronic products to the website, including product details, images, and pricing, so that I can always keep the store up to date with new items.

Acceptance Criteria: 

• The admin should have a dedicated "Add Product" section in the admin panel.

• The admin should be able to enter the product name, description, category, images, specifications, and price.

• After adding a product, it should be immediately visible on the user side.

**User Story 15:**

As an administrator, I want to update the information on existing products, such as their descriptions, prices, and availability so that I can accommodate any changes.

Acceptance Criteria: 

• The admin should have the ability to edit product details from the admin panel.

• The admin should be able to modify the product's name, description, price, and availability status.

• After making changes, the updated information should be reflected on the user side.


**User Story 16:**

As an administrator, I want to remove products from the website that are no longer available or relevant, so that redundant or unavailable products are not shown to customers.

Acceptance Criteria: 

• The admin should be able to access the list of products from the admin dashboard.

• For each product, there should be a "Remove" button.

• Clicking the button should prompt the admin for confirmation before deleting the product.

• After deletion, the product should no longer be visible to users.

**User Story 17:**

As an Administrator, I want to send a notification to the site users, so that they will receive weekly/monthly updates.

Acceptance Criteria:

•	All Site Users will receive email notifications about updates such as new products being added or being on discount.

•	Users are allowed to unsubscribe from weekly notifications.

•	The Administrator has to provide and write the updated information regarding which product they want to advertise.

**User Story 18:**

As a customer, I want to be able to apply coupon codes during checkout to get discounts on my purchases.

Acceptance Criteria:

•	Customers can enter coupon codes to get discounts.

•	Specific coupons will offer specific discounts.


**User Story 19:**

As a customer, I want to have a responsive and user-friendly interface that works well on both desktop and mobile devices, so that I can use the site from anywhere.

Acceptance Criteria:

•	The UI/UX has to be user-friendly and easy to use and navigate.

•	The interface should use simple language as much as possible.

•	The UI should be responsive to accommodate both PC and phone.

**User Story 20:**

As an administrator, I want to generate sales reports and analytics so that I can track the performance of different products and categories.

Acceptance Criteria:

•	The admin panel should have a dedicated "Reports" section where the admin can access sales reports and analytics.

•	The generated sales report should include total revenue, the total number of orders, and a breakdown of sales by product categories for the 
        selected time.

•	The reports should be exportable in common formats (e.g., PDF or CSV) for further analysis and sharing.




## 3.2 Non-Functional Requirements

**Performance Requirements:**

•	The system must not accumulate high numbers of users without any fault.

•	Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**

•	The system will use a secure database.

•	Normal users can just read or write information, but they cannot edit or modify existing information.

**Quality**

•	OS must handle expected or non-expected errors in ways that prevent loss of information and long downtime.

•	Quality of products and services should be monitored and updated.

**Safety Requirements**

•	System use must not cause any harm to human users.

•	Product and reviews should be monitored.



***

# Appendices
 

## Appendix A


## Glossary

SRS: A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

HTML:  The HyperText Markup Language is the standard markup language for documents designed to be displayed in a web browser. It defines the meaning and structure of web content.

CSS:  Cascading Style Sheets is a style sheet language used for describing the presentation of a document written in a markup language such as HTML.
SQL: Structured query language is a programming language for storing and processing information in a relational database.

