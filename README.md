# UrbanPlate — Food Delivery Web Application

## Project Overview

UrbanPlate is an independently developed food delivery web application designed to replicate features found in online food ordering platforms.

The project was created during an extended period of medical leave to further develop front-end development skills through self-directed learning and hands-on experience.

Built primarily with React and integrated with Supabase, UrbanPlate includes standard features such as account management, dynamic checkout, and order history.

## Key Features

### User Authentication
- User registration, login, and sign-out functionality.
- Authentication validation and user feedback.

### Food Menu and Shopping Cart
- Dynamic food menu that retrieves and display product information from Supabase.
- Individual product pages displaying additional information about the product 
- Functionality to add, remove, and update product quantity
- Automatically updated cart quantities and pricing.

### Delivery Preferences and Scheduling
- Retrieve and display all previously saved delivery addresses.
- Automatically populate the delivery address field with the address marked as default.
- Allow users to select or change their preferred delivery date and time.
- Dynamically display delivery date and time options based on the current date and time.
- Prevent users from confirming delivery times that fall outside the store's operating hours, with a closing time of 5:00 PM.

### Dynamic Checkout
- Display an order summary with product details, pricing, quantities, and item removal functionality
- Dynamically calculate and display the payment summary, showing delivery fees, discounts, packaging fees, and the total amount.
- Retrieve and display all previously saved payment methods.
- Disable payment options when the shopping cart is empty.

### Profile Management
- Update personal account information and passwords.
- Manage saved delivery addresses and payment cards.

### Order History
- Display a list of previous orders, with each order card showing the order date and time, items ordered, item quantities, and prices.
- Allow users to reorder a previous order, adding all items from the selected order back to the shopping cart.
- Simulate order progress by automatically updating order statuses from "Preparing" to "Delivering" and "Delivered" over time.

### Error Handling and User Feedback
- Form validation and error messages for supported authentication and account operations.
- Confirmation dialogs and success or error notifications for relevant user actions.

### Supabase Integration
- Integrate Supabase to store, retrieve, and manage application data

## Technologies Used
 Front-end: React, JavaScript, HTML5, CSS3 |
 Backend-as-a-Service: Supabase
 Routing: React Router 
 Development tooling: Vite, npm 

## Libraries Used
 HTTP requests: Axios 
 Date and time: Day.js 
 Dialogs and notifications:  SweetAlert2 
 Icons:  Font Awesome 

## Project Demonstration

A recorded walkthrough demonstrating the application's main features and user interactions.

https://youtu.be/odUi4GpYveQ

