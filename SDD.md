# Table of contents
1. [Introduction](#Introduction)
2. [Software Architectural](#Software-Architectural)
3. [Design Patterns and Principles](#Design-Patterns-and-Principles)
4. [Data Design](#Data-Design)
5. [UI Design](#UI-Design)
6. [Dependencies](#Dependencies)




# Introduction

## Purpose 

These platforms encourage connection and dialogue among book lovers, thereby improving the overall reading experience. The online bookstore attempts to provide exceptional customer service so that customers have a pleasant buying experience. This includes elements such as safe payment methods and responsive customer service. It describe the functionality of the platform and how it works. 

## Scope

The website design and functionality including features like search and filtering options, personalized suggestions, user reviews and simple payment procedure. Determine the types of books to provide, such as authors, and formats. Set up secure payment methods and speed the checkout process. Provide a simple and attractive design of the interface.

# Software Architectural

## Overview
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/ComponentDiagram.png)

1. The frontend interface is the user-facing component of the system that renders the bookstore's web pages or mobile app screens. It consists of several features, including the public website, homepage, book listings, search capabilities, user authentication, shopping cart, and payment webapp.

2. Back End Services: 
* User Management: Manages user login, registration, profile management, and authorization.
* Product Management: Manages the book catalog, which includes adding new titles, updating metadata, and categorizing them.
* Order Management: oversees the full

3. The Database maintains many sorts of data required for the system's operation, such as user information, product information, stock availability, and transaction records. It is critical for maintaining data integrity, consistency, and reliability.

4. Integration APIS: 
* Payment Gateway: Its responsible of the payment and the authentication of the transaction made by the customer, and the one used in this project is PayPal API
* SMS Gateway: Its responsible of sending an SMS message to the user to confirm the order and the payment.

## Components
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/classDiagram.png)

* User: A user of the bookstore system. It includes features like userId, username, password, and email. Users can log in, browse books, search for books, add goods to their cart, view their cart, and then check out.
* Book: This is a book that is offered in the bookstore. It contains attributes such as bookId, title, author, price, quantityAvailable, and genre. Users can obtain book information such as the title, author, price, number available, and genre.
* Cart: This represents a user's shopping cart. It includes a map of goods (books) and their quantities. Users can add and remove things from their carts, update item quantities, retrieve cart items, and calculate total amounts.
* Order: Represents a user's order. It contains attributes like orderId, user, items, totalAmount, and status. Users can place orders, view order details, and cancel orders.

## Interactions
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/ss1.drawio.png)

1. Searching for Books

   * The customer initiates a search for books by sending a request to the Website.
   * The website forwards this request to the BookStore to retrieve the book inventory.
   * BookStore queries its database or inventory system and returns a list of available books to the Website.
   * The website displays the search results to the Customer.

2. Viewing Book Details

   * The customer selects a book to view its details from the search results.
   * The website sends a request to the BookStore to get detailed information about the selected book.
   * BookStore retrieves the book details from its database and sends this information back to the Website.
   * The website displays the book details to the Customer.

3. Adding a Book to the Cart

   * The customer decides to add the book to their cart and sends an add-to-cart request to the Website.
   * The website processes this request and updates the cart.
   * The website confirms the addition to the cart and notifies the Customer.

4. Checkout

   * The customer proceeds to checkout after adding books to the cart.
   * The website initiates the checkout process.
   * During the checkout process, the Website interacts with the Payment system to process the payment.
   * The payment system handles the payment processing and returns a payment confirmation to the Website.
   * The website then confirms the successful checkout to the Customer.


# Design Patterns and Principles
## Patterns
* Observer Pattern <br>- Order Status Notifications: Allows the system to notify the customer about his/her order status updates.
* Model-View-Controller(MVC) <br>- The model is responsible for managing the data of this website <br>- The view is responsible for displaying the data provided by the Model to the user. <br>- The controller receives user input from the view, processes it, and returns the results to the view.

## Principles
* Single Responsibility Principle (SRP) <br>- Each class has a single responsibility: <br>1. Order class has the details of the order. <br>2. Book class has the book details. <br>3. Customer class has the customer details. <br>4. Cart class has the details of the items that the customer added.

# Data Design

## ERD
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/ERD.drawio.png)

# UI Design

## App Map 
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/Landing%20Page%20(2).png)

## WireFrame
[WireFrame Link](https://www.figma.com/proto/fGeEp0lZAHmSMubtQdPumq/WireFrameProject?page-id=0%3A1&type=design&node-id=2-72&viewport=1214%2C716%2C0.27&t=aOv5OJN6GZ3c8pOZ-1&scaling=min-zoom&mode=design)

## Mock-up
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/Wireframe%20Flowchart%20Whiteboard%20(1).png)

## Prototype
[Prototype Link](https://www.figma.com/proto/jQRDJvcv0Glyq1aIHtfGHP/BookStore?page-id=0%3A1&node-id=3-14&viewport=64%2C652%2C0.42&t=lKbvv6XPxo0i87IY-1&scaling=scale-down&starting-point-node-id=3%3A14)

# Dependencies
## External libraries
* Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. It is easy to use and offer various amount of functionalities that helps us to develop a good website.

## Services
* We used PayPal API to offer authentication to the paypment made by the customer for the order, and because it offers a safe way of making transactions