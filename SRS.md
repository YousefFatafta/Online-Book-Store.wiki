# Table of contents
1. [Introduction](#Introduction)
2. [Actors and roles](#Actors-Roles)
3. [Use Case](#Use-Case)
4. [Context diagram](#Context-Diagram)
5. [Functional Requirements](#Functional-Requirements)
6. [Quality Attributes](#Quality-Attributes)
7. [Constraints](#Constraints)
8. [Assumptions](#Assumptions)

# Introduction

Welcome to our website, where we made reading much simpler and easier to you, this website would be the best way to achieve our goal, which is to increase the amount of readers in the world. Our website assures a simple and an easy way of interaction between the user and the website, and the main purpose of our website is to show people how interesting reading books could be, from thrillers to mystery, we offer a wide collection of books that you will like.

# Actors/ Roles
- Customer: accessing the website to borrow or buy books.
- Administrator: Responsible for managing the website, user accounts, and security.

# Context Diagram
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/Context1.drawio.png)

# Use Case
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/use%20case%20drawio22.drawio.png)

## Use Case Specification

|Use Case: Borrow Book|
|----------------|
|ID: 1|
|Brief description: The customer can borrow a book from the website.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the customer press on borrow book. <br> 2. The book is added to the cart. <br> 3. The customer makes his/hers payment.|
|Postconditions: <br> 1. The system sends an SMS message to the customer to confirm. <br> 2. The customer receives his delivery in 2 days.|
|Alternative flows: None.| 


|Use Case: Buy Book|
|----------------|
|ID: 1|
|Brief description: The customer can buy a book from the website.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the customer press on buy book. <br> 2. The book is added to the cart. <br> 3. The customer makes his/hers payment.|
|Postconditions: <br> 1. The system sends an SMS message to the customer to confirm. <br> 2. The customer receives his/hers delivery in 2 days.|
|Alternative flows: None.| 


|Use Case: Make payment|
|----------------|
|ID: 1|
|Brief description: When the customer wants to order, he/she has to make his/hers payment using their credit/debit card.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the customer has some items in the cart <br> 2. He/she presses on make payment.|
|Postconditions: <br> 1. The system sends an SMS message to the customer with the receipt.|
|Alternative flows: None.| 


|Use Case: Login|
|----------------|
|ID: 1|
|Brief description: When the customer wants to make any payment or ordering he/she has to be logged in.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: SignUp.|
|Main Flow:<br> 1. The use case starts when the customer needs to login <br> 2. He/she should have an account to do so.|
|Postconditions: <br> 1. The system sends an SMS message to the customer with the receipt.|
|Alternative flows: 1. If the customer does not have an account, they should signup.|


# Functional Requirements

1. The website shall allow the customer to login and signup.
2. The website shall have attractive pictures of books.
3. The website shall have a small description of every book.
4. The website shall offer some security, for secure payments.
5. The website shall be able to verify the location of the customer.
6. The website shall have a hard copy of the book.
7. The website shall have a soft copy of the book.
8. The website shall allow the customers to borrow books.

# Quality Attributes

1. The website shall have a classic theme.
2. The website shall be highly responsive.
3. The website shall be easy to interact with.

# Constraints

1. Development and deployment timelines shall be defined.
2. The website development shall be committed to the limitations of the chosen technology.

# Assumptions

1. Users are familiar with basic website navigation and interaction.
2. Customers provide precise information during registration and transactions.
