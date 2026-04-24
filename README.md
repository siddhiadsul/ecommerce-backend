# ecommerce-backend
Spring Boot E-commerce Backend with JWT

# 🛒 E-Commerce Backend (Spring Boot)

## 📌 Project Overview
This project is a backend system for an E-Commerce application developed using **Spring Boot**. It handles core functionalities such as user authentication, product management, cart operations, and order processing using RESTful APIs.

The project follows a **3-tier architecture** (Controller, Service, Repository) and uses **JWT-based authentication** for secure API access.

---

## 🚀 Features

- 🔐 User Registration & Login (JWT Authentication)
- 📦 Product Management (Add, Update, View)
- 🛒 Cart System (Add to cart, View cart)
- 📑 Order Processing (Convert cart to order)
- 🗄️ MySQL Database Integration
- ⚙️ REST API based architecture

---

## 🛠️ Tech Stack

- **Language:** Java  
- **Framework:** Spring Boot  
- **Security:** Spring Security + JWT  
- **Database:** MySQL  
- **ORM:** Hibernate (JPA)  
- **API Testing:** Postman  
- **Build Tool:** Maven  

---

## 🧱 Project Structure
com.ecommerce.backend
│
├── controller # Handles API requests
├── service # Business logic
├── repository # Database operations (JPA)
├── model # Entity classes
├── security # JWT & Security config
└── config # Application configuration


---

## ⚙️ Setup & Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/siddhi adsul/ecommerce-backend.git
2️⃣ Open project in IDE

Use IntelliJ IDEA / VS Code

3️⃣ Configure MySQL

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

jwt.secret=your-secret-key

📡 API Endpoints
🔐 Authentication
POST /api/auth/register
POST /api/auth/login

📦 Products


GET /api/products


POST /api/products


PUT /api/products/{id}


DELETE /api/products/{id}



🛒 Cart


POST /api/cart/add?userId=1&productId=1&qty=2


GET /api/cart/{userId}


DELETE /api/cart/{id}



📑 Orders


POST /api/orders/place?userId=1


GET /api/orders/{userId}



🔑 Authentication
After login, you will receive a JWT token.
👉 Use it in headers:
Authorization: Bearer <your_token>

🧪 Testing
Use Postman to test all APIs.

⚠️ Known Issues


Order API may require valid cart data


Token expiration can cause 403 errors


No frontend integration yet



🔮 Future Enhancements


Frontend integration (React/Angular)


Payment gateway integration


Product search & filtering


Role-based access control (Admin/User)


Swagger API documentation



📚 Learning Outcomes


REST API development


JWT Authentication


Spring Boot architecture


Database integration using JPA


Debugging real-world backend issues



👩‍💻 Author
Siddhi Adsul

⭐ Acknowledgment
This project was developed as part of an internship to gain hands-on experience in backend development using Spring Boot.
---# 🔥 What to do now1. Create file → `README.md`  2. Paste this content  3. Replace:   - `your-username`   - `yourpassword`   - `your-secret-key`---# 💡 Pro TipAfter uploading this:👉 Your GitHub will look **very professional**  👉 Good for **placements + viva**---If you want next:👉 I can **add screenshots section**  👉 OR **fix your order API issue once and for all**
