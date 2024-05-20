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
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/Context2.drawio.png)

# Use Case
![](https://github.com/YousefFatafta/Online-Book-Store/blob/main/use%20case%20drawio23.drawio.png)

## Use Case Specification

|Use Case: Borrow Book|
|----------------|
|ID: 1|
|Brief description: <br> The customer can borrow a book from the website.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the customer press on borrow book. <br> 2. The book is added to the cart. <br> 3. The customer makes his/hers payment.|
|Postconditions: <br> 1. The system sends an SMS message to the customer to confirm. <br> 2. The customer receives his delivery in 2 days.|
|Alternative flows: None.| 


|Use Case: Buy Book|
|----------------|
|ID: 2|
|Brief description: <br> The customer can buy a book from the website.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the customer press on buy book. <br> 2. The book is added to the cart. <br> 3. The customer makes his/hers payment.|
|Postconditions: <br> 1. The system sends an SMS message to the customer to confirm. <br> 2. The customer receives his/hers delivery in 2 days.|
|Alternative flows: None.| 


|Use Case: Make payment|
|----------------|
|ID: 3|
|Brief description: <br> When the customer wants to order, he/she has to make his/hers payment using their credit/debit card.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the customer has some items in the cart <br> 2. He/she presses on make payment.|
|Postconditions: <br> 1. The system sends an SMS message to the customer with the receipt.|
|Alternative flows: None.| 


|Use Case: Login|
|----------------|
|ID: 4|
|Brief description: <br> When the customer wants to make any payment or ordering he/she has to be logged in.|
|Primary Actors: Customer.|
|Secondary Actor: None.|
|Preconditions: SignUp.|
|Main Flow:<br> 1. The use case starts when the customer needs to login <br> 2. He/she should have an account to do so.|
|Postconditions: <br> 1. The system sends an SMS message to the customer with the receipt.|
|Alternative flows: 1. If the customer does not have an account, they should signup.|


|Use Case: Manage Website|
|----------------|
|ID: 5|
|Brief description: <br> The administrator manages which books should be added/removed from the website.|
|Primary Actors: Administrator.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The use case starts when the administrator presses on add book <br> 2. He/she can add the books.|
|Postconditions: <br> 1. The website will be updated with the new books.|
|Alternative flows: None.|


|Use Case: Manage Customer Account|
|----------------|
|ID: 6|
|Brief description: <br> The administrator manages the customers account in case of any issue.|
|Primary Actors: Administrator.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The administrator logs into the system and navigates to the account management section. <br> 2. The administrator selects the user account they need to manage, typically identified by a unique identifier or username. <br> 3. The system displays the details of the selected user account, including personal information, account status, and any relevant settings.|
|Postconditions: <br> 1. The user account has been successfully managed, and any issues or concerns have been addressed by the administrator.|
|Alternative flows: None.|


|Use Case: Manage Security|
|----------------|
|ID: 7|
|Brief description: <br> The administrator reviews and adjusts security settings to mitigate vulnerabilities and ensure system integrity and compliance.|
|Primary Actors: Administrator.|
|Secondary Actor: None.|
|Preconditions: None.|
|Main Flow:<br> 1. The administrator logs into the system and navigates to the security management section. <br> 2. The system presents the current security configurations, including access controls, authentication methods, and any other relevant security measures. <br> 3. The administrator reviews the security settings to identify any potential vulnerabilities, anomalies, or breaches. <br> 4. If any security issues are identified, the administrator takes appropriate actions. <br> 5. The administrator applies any necessary security updates or patches to the system to address known vulnerabilities and ensure compliance with best practices.|
|Postconditions: <br> 1. The system's security settings have been reviewed and adjusted as necessary to address any identified concerns or vulnerabilities. <br> 2. Security updates have been applied to the system to enhance protection against potential threats and ensure compliance with security standards.|
|Alternative flows: None.|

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
