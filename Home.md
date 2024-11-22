**Welcome to the AirTime wiki!**

## Overview

AirTime is an intuitive flight booking system that was created to make life easier on both the admin and customer sides. It allows customers to easily search for flights that fit their preferences, view details such as destinations, times of departure, and prices, and subsequently book them with ease. The admins manage the backend by adding and removing flight information in the system to update it. Accordingly, the system will include vigorous user authentication, which caters to personalized dashboards for Admins and Customers. While customers can see their bookings and manage their traveling plans accordingly, admins will be able to review the flight schedules and availability. Built with usability in mind, AirTime boasts an intuitive, straightforward design and payment processing for booking. This combination of functionality and accessibility removes most of the hassles which makes AirTime perfectly suitable for users.

## Team 12 Group Members

- Hena Patel (henap741)
- Ossama Benaini (Obenaini) 
- Dilpreet Bansi (DilpreetBansi)

## Architecture

- [Architecture Design](https://github.com/hvpham-yorku/AirTime/wiki/Architecture-Design)

## Code Breakdown

The AirTime application uses the Model-View-Controller design pattern to separate an application into three interconnected parts. This pattern provides a loose coupling between the business logic, representation of data, and user interface, facilitating code maintainability, scalability, and testability. The MVC architecture also supports collaborative development by enabling developers to work independently on each layer.

The following is a high-level overview of the structure and functionality that comprise the AirTime application. This explains various components, the roles these components play, and how they interact in order to attain the system's objective.

**Controller**

This layer is responsible for controlling the core logics of the application and works as an intermediary between View and Model. It processes every user input coming from the View, executes the business logics using Model, and returns processed data or results back to the View.

Controller:
Handle all the user actions: login, registration, flight search, ticket booking.
Verify inputs and ensure secured interaction with the Model layer.
Allows the View to communicate with the Model.

**AirTime Main Class**

This is the main class of AirTime and it acts as an entry point. This is used to create an instance of the application and to be displayed to the users, which is called Welcome Page.
Welcome Page:
This gives options to the users to log in or register themselves.
Provides navigation options to Admins and Customers to their respective dashboards.

**Models**

This component defines the core data structures of the application and implements the data operations. It interacts with the database for fetching, updating, or removing data as required.

User: Maintains user information, including roles (Admin/Customer) and login credentials.
Flight: Flight details comprise flight number, destination, departure time, and price.
Booking: The data for booking records a customer with a flight.
Transaction: Processes the payment/financial data for bookings.
Model classes are responsible for ensuring consistency of data, validation, and database queries.

**View**

The View is a representation; it is implemented with Java Swing. It shows data to the user and collects the user's actions, then sends it to the Controller.

Welcome Page: As the name suggests, this page allows users to log in or register.
Register Page: This page provides a form for new users to create an account.
Login Page: If one is already a user, then they can authenticate themselves through this page.
Admin Dashboard: Allows Admins to add or delete flight information.
Customer Dashboard: Lets Customers search for and book flights, and view their bookings.
Each View class is designed to offer a user-friendly and intuitive interface, ensuring a smooth user experience.
