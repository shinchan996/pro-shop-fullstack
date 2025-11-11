# 🛍️ Pro Shop - Full Stack E-Commerce Platform

**Professional e-commerce application built with Spring Boot, React, and MySQL**

[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.x-blue.svg)](https://reactjs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)](https://www.mysql.com/)

## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)

## ✨ Features

### Backend (Spring Boot)
- 🔐 JWT Authentication & Authorization
- 📦 RESTful API with proper error handling
- 🗃️ MySQL database with JPA/Hibernate
- 🔄 CRUD operations for products, users, and orders
- 📝 Input validation and exception handling
- 🔒 Role-based access control (User/Admin)
- 📊 Swagger/OpenAPI documentation

### Frontend (React)
- 🎨 Modern, responsive UI design
- 🛒 Shopping cart functionality
- 👤 User authentication (login/register)
- 📱 Mobile-friendly interface
- 🔍 Product search and filtering
- ⚡ Fast and optimized performance

## 🛠️ Tech Stack

### Backend
- **Framework:** Spring Boot 3.x
- **Language:** Java 17+
- **Database:** MySQL 8.0
- **ORM:** Spring Data JPA
- **Security:** Spring Security + JWT
- **Build Tool:** Maven
- **Documentation:** Swagger/OpenAPI

### Frontend
- **Library:** React 18.x
- **HTTP Client:** Axios
- **Routing:** React Router DOM
- **Styling:** CSS3 / Bootstrap (optional)
- **Build Tool:** Create React App

## 📁 Project Structure

```
pro-shop-fullstack/
├── backend/                    # Spring Boot backend
│   ├── src/main/java/com/shop/
│   │   ├── config/            # Security, CORS, Swagger configs
│   │   ├── controller/        # REST API controllers
│   │   ├── dto/               # Data Transfer Objects
│   │   ├── exception/         # Custom exceptions
│   │   ├── model/             # JPA entities
│   │   ├── repository/        # Database repositories
│   │   ├── security/          # JWT, UserDetails
│   │   └── service/           # Business logic
│   ├── src/main/resources/
│   │   └── application.properties
│   └── pom.xml
├── frontend/                   # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/        # React components
│   │   ├── pages/             # Page components
│   │   ├── services/          # API services
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Java 17 or higher
- Node.js 16+ and npm
- MySQL 8.0+
- Maven 3.6+
- IDE (IntelliJ IDEA / VS Code)

### Backend Setup

1. **Clone the repository**
```bash
git clone https://github.com/shinchan996/pro-shop-fullstack.git
cd pro-shop-fullstack/backend
```

2. **Configure MySQL database**
Create a database named `proshop`:
```sql
CREATE DATABASE proshop;
```

3. **Update `application.properties`**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/proshop
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

4. **Run the backend**
```bash
mvn clean install
mvn spring-boot:run
```

Backend will run on: `http://localhost:8080`

### Frontend Setup

1. **Navigate to frontend directory**
```bash
cd ../frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the development server**
```bash
npm start
```

Frontend will run on: `http://localhost:3000`

## 📚 API Documentation

Once the backend is running, access Swagger UI:
```
http://localhost:8080/swagger-ui.html
```

### Main API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | User login |
| GET | /api/products | Get all products |
| GET | /api/products/{id} | Get product by ID |
| POST | /api/products | Create product (Admin) |
| PUT | /api/products/{id} | Update product (Admin) |
| DELETE | /api/products/{id} | Delete product (Admin) |
| GET | /api/cart | Get user cart |
| POST | /api/cart/add | Add item to cart |
| DELETE | /api/cart/remove/{id} | Remove from cart |

## 🔧 Configuration

### Environment Variables (Backend)
```properties
SERVER_PORT=8080
DB_URL=jdbc:mysql://localhost:3306/proshop
DB_USERNAME=root
DB_PASSWORD=yourpassword
JWT_SECRET=your-secret-key
JWT_EXPIRATION=86400000
```

### Environment Variables (Frontend)
Create `.env` file in frontend directory:
```
REACT_APP_API_URL=http://localhost:8080/api
```

## 🧪 Testing

### Backend Tests
```bash
cd backend
mvn test
```

### Frontend Tests
```bash
cd frontend
npm test
```

## 🚢 Deployment

### Backend (Heroku/AWS/Railway)
```bash
mvn clean package
java -jar target/proshop-backend-0.0.1-SNAPSHOT.jar
```

### Frontend (Vercel/Netlify)
```bash
npm run build
# Deploy the 'build' folder
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Shinchan996**
- GitHub: [@shinchan996](https://github.com/shinchan996)

## 🙏 Acknowledgments

- Spring Boot Documentation
- React Documentation
- MySQL Community
- Open Source Community

---

⭐ **Star this repository if you find it helpful!**