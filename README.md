E-Commerce Web Application

Project Overview

A full-stack E-Commerce Web Application developed as part of the Thiranex Internship – Task 3.

The application allows users to browse products, add products to their shopping cart, place demo orders, and track order status. Admin users can manage products and orders.

Key Features

- Product Catalog
- Add to Cart
- Update Cart Quantity
- Checkout Functionality
- User Registration and Login
- Admin/User Role-Based Access
- Admin Product Management
- Order Tracking
- Backend Integration
- REST API Integration
- Database Integration
- Responsive Web Design

Technologies Used

Frontend:

- HTML5
- CSS3

Backend:

- Python Flask

Database:

- SQLite

Authentication:

- Password Hashing
- Session Management

Tools:

- Google Colab
- GitHub

Project Structure

E_Commerce_Web_Application/
├── app.py
├── requirements.txt
├── Procfile
├── README.md
├── templates/
│   ├── index.html
│   ├── auth.html
│   ├── cart.html
│   ├── orders.html
│   └── admin.html
└── static/
    └── style.css

Installation and Execution

1. Install dependencies:

pip install -r requirements.txt

2. Run the application:

python app.py

3. Open your browser:

http://127.0.0.1:5000

4. Register an account and log in.
5. Browse products and add items to the cart.
6. Place an order and view order history.

REST API Endpoints

- GET "/api/products" – Retrieve product details.
- GET "/api/orders" – Retrieve the logged-in user's orders.

Database

The SQLite database stores:

- User account information
- Product details
- Order information
- Order item details

Expected Outcome

A functional online store demonstrating product management, shopping cart operations, checkout, role-based authentication, backend integration, and order tracking.

Important Notes

- Checkout is a demo process; no real payment gateway is connected.
- Admin access is available to accounts assigned the admin role.
- SQLite is used in this demo. The original task also lists MySQL, PostgreSQL, and MongoDB as database options.
- Live deployment has not yet been completed.

Author

[Student Name]

Thiranex Internship

Task 3 – E-Commerce Web Application
