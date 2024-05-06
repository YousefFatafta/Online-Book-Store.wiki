# Table of contents
1. [Data Design](#Data-Design)
2. [UI Design](#UI-Design)
3. [Architectural Design](#Architectural-Design)

# Introduction

## Purpose 

Successful online bookshops build reader community through features such as book clubs, discussion forums and author events. These platforms encourage connection and dialogue among book lovers, thereby improving the overall reading experience.A professional online bookstore attempts to provide exceptional customer service so that customers have a pleasant buying experience. This includes elements such as safe payment methods and responsive customer service.

## Scope

The website or apps design and functionality including features like search and filtering options, personalized suggestions, user reviews and simple payment procedure.Determine the types of books to provide, such as  authors, and formats.Set up secure payment methods and speed the checkout process.Provide responsive and helpful customer assistance via email, live chat and phone to address concerns, resolve issues and improve the purchasing experience.

# Data Design

## ERD
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/ERD.drawio.png)

# UI Design

## App Map 
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/Landing%20Page%20(1).png)

## WireFrame

## Mock-up
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/WireFrame.png)

## Prototype
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/prototype.png)

# Architectural Design

##
## Component Diagram
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/ComponentDiagram.png)

### Overview
1. The frontend interface is the user-facing component of the system that renders the bookstore's web pages or mobile app screens. It consists of several features, including the homepage, product listings, search capabilities, user authentication, shopping cart, and payment procedure.

2. Back End Services: 
* User Management: Manages user login, registration, profile management, and authorization.
* Product Management: Manages the book catalog, which includes adding new titles, updating metadata, and categorizing them.
* Order Management: oversees the full

3. The Database maintains many sorts of data required for the system's operation, such as user profiles, product information, order details, and transaction records. It is critical for maintaining data integrity, consistency, and reliability.

4. Integration APIS: 
* Social Media Platforms: Integrates with social media platforms to enable user authentication, sharing, and marketing.
* Reviews and Ratings: Connects with third-party services to collect and show book reviews and ratings.

## Class Diagram
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/classDiagram2.drawio.png)

### Components

* User: A user of the bookstore system. It includes features like userId, username, password, and email. Users can log in, browse books, search for books, add goods to their cart, view their cart, and then check out.
* Book: This is a book that is offered in the bookstore. It contains attributes such as bookId, title, author, price, quantityAvailable, and genre. Users can obtain book information such as the title, author, price, number available, and genre.
* Cart: This represents a user's shopping cart. It includes a map of goods (books) and their quantities. Users can add and remove things from their carts, update item quantities, retrieve cart items, and calculate total amounts.
* Order: Represents a user's order. It contains attributes like orderId, user, items, totalAmount, and status. Users can place orders, view order details, and cancel orders.

## Sequence Diagram
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/ss1.drawio.png)

### Interactions


