# E-commerce-System
Our DBMS mini project is an e-commerce database system, built as a two-person team. The goal was to store users, products, carts and orders reliably, so a shopping site could let customers browse products, add items to a cart and place orders.

Design: we started with ER diagrams that identified the main entities (users, products, cart, orders) and their relationships, including primary and foreign keys such as user ID, product ID and cart ID, and one-to-many links such as one user placing many orders.

Implementation: we implemented the design in MongoDB, in a database named ecom with collections for users, products, orders, order items and payments. Order items reference orders and products by ID, and payments reference both the order and the user, so related data stays connected without being duplicated. We loaded sample data: several users, 15 products in categories such as electronics and accessories, and order and payment records with statuses like Completed and Pending.

Python: I used pymongo and pandas to read each collection and export it to Excel sheets, which let us check the stored data and include it in our report and presentation.
