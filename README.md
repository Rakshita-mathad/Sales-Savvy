# Sales Savvy – E-Commerce Shopping Application

A full stack e-commerce web application where customers can browse products, manage a shopping cart and place orders, and admins can manage products and users from a dashboard.

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React.js, JavaScript, HTML5, CSS3, Vite |
| Backend | Java, Spring Boot, Spring Data JPA, Hibernate, REST APIs |
| Database | MySQL |
| Security | JWT (JSON Web Token) authentication with a request filter |
| Tools | Git, GitHub, Spring Tool Suite, VS Code, Maven |

## Features

**Customer**
- User registration and login with JWT-based authentication
- Browse products by category
- Add items to the cart and view the cart
- Place orders and view order details
- Payment module for completing orders

**Admin**
- Separate admin login
- Admin dashboard to manage products and users
- Business overview section

## Project Structure

```
Sales-Savvy
├── backend     Spring Boot REST API (controllers, services, repositories, entities, JWT filter)
└── frontend    React + Vite web application
```

## Getting Started

### Prerequisites
- Java 17 or later
- Node.js and npm
- MySQL 8

### 1. Set up the database
1. Start MySQL and create an empty database for the project.
2. Open `backend/src/main/resources/application.properties`.
3. Set your MySQL URL, username and password.

### 2. Run the backend
```bash
cd backend
mvnw spring-boot:run
```
The API starts on **http://localhost:9090**.

### 3. Run the frontend
```bash
cd frontend
npm install
npm run dev
```
Open the local URL shown in the terminal (usually http://localhost:5173).

## API Modules

- **Auth** – register, login, JWT token handling
- **Products** – product and category listing
- **Cart** – add, update and remove cart items
- **Orders** – create and view orders
- **Payment** – payment processing for orders
- **Admin** – product, user and business management

## Author

**Rakshita Mathad**
[GitHub](https://github.com/Rakshita-mathad) | [LinkedIn](https://linkedin.com/in/rakshita-mathad-2984a927b)
