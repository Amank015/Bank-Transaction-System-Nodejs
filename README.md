# 🏦 Bank Transaction System

A backend REST API for managing bank accounts and transactions. The system provides secure user authentication, account management, balance tracking, and money transfer functionality using **Node.js, Express.js, MongoDB, and JWT**.

## 🚀 Features

* User registration and login
* JWT-based authentication
* Secure password handling
* Create and manage bank accounts
* Check account balance
* Deposit money
* Withdraw money
* Transfer money between accounts
* Transaction history
* Protected API routes
* Input validation and error handling
* RESTful API architecture

## 🛠️ Tech Stack

| Technology | Purpose                        |
| ---------- | ------------------------------ |
| Node.js    | Backend runtime                |
| Express.js | REST API framework             |
| MongoDB    | Database                       |
| JavaScript | Programming language           |
| JWT        | Authentication & authorization |
| Postman    | API testing                    |

## 📁 Project Structure

```text
bank-transaction-system/
│
├── src/
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── account.controller.js
│   │   └── transaction.controller.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── account.model.js
│   │   └── transaction.model.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── account.routes.js
│   │   └── transaction.routes.js
│   │
│   ├── middleware/
│   │   └── auth.middleware.js
│   │
│   ├── config/
│   │   └── db.js
│   │
│   └── app.js
│
├── server.js
├── .env
├── .gitignore
├── package.json
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd bank-transaction-system
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 4. Start the server

For development:

```bash
npm run dev
```

For production:

```bash
npm start
```

The API will be available at:

```text
http://localhost:5000
```

## 🔐 Authentication Flow

The application uses **JWT-based authentication**.

1. User registers an account.
2. User logs in using email/username and password.
3. Server validates the credentials.
4. Server generates a JWT.
5. Client sends the JWT with protected API requests.
6. Authentication middleware verifies the token before allowing access.

Example:

```http
Authorization: Bearer <your-jwt-token>
```

## 🔄 Transaction Flow

A typical money transfer works as follows:

```text
User Login
    ↓
JWT Authentication
    ↓
Select Sender & Receiver
    ↓
Validate Account Details
    ↓
Check Sender Balance
    ↓
Process Transaction
    ↓
Update Account Balances
    ↓
Create Transaction Record
    ↓
Return Transaction Response
```

## 📌 API Endpoints

### Authentication

| Method | Endpoint             | Description         | Auth |
| ------ | -------------------- | ------------------- | ---- |
| POST   | `/api/auth/register` | Register a new user | No   |
| POST   | `/api/auth/login`    | Login user          | No   |
| POST   | `/api/auth/logout`   | Logout user         | Yes  |

### Accounts

| Method | Endpoint                    | Description           | Auth |
| ------ | --------------------------- | --------------------- | ---- |
| POST   | `/api/accounts`             | Create bank account   | Yes  |
| GET    | `/api/accounts/:id`         | Get account details   | Yes  |
| GET    | `/api/accounts/:id/balance` | Check account balance | Yes  |

### Transactions

| Method | Endpoint                     | Description             | Auth |
| ------ | ---------------------------- | ----------------------- | ---- |
| POST   | `/api/transactions/deposit`  | Deposit money           | Yes  |
| POST   | `/api/transactions/withdraw` | Withdraw money          | Yes  |
| POST   | `/api/transactions/transfer` | Transfer money          | Yes  |
| GET    | `/api/transactions`          | Get transaction history | Yes  |

> Endpoint names can be adjusted according to the actual implementation.

## 💰 Example Transfer Request

```http
POST /api/transactions/transfer
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

```json
{
  "receiverAccountId": "64f123456789",
  "amount": 5000
}
```

Example response:

```json
{
  "success": true,
  "message": "Money transferred successfully",
  "transaction": {
    "amount": 5000,
    "type": "TRANSFER",
    "status": "COMPLETED"
  }
}
```

## 🗄️ Database Models

### User

```text
User
├── name
├── email
├── password
└── createdAt
```

### Account

```text
Account
├── userId
├── accountNumber
├── balance
└── createdAt
```

### Transaction

```text
Transaction
├── senderAccount
├── receiverAccount
├── amount
├── type
├── status
└── createdAt
```

## 🛡️ Security

The API implements:

* JWT authentication
* Protected routes
* Password hashing
* Authentication middleware
* Request validation
* Centralized error handling
* Environment variables for sensitive configuration

> **Note:** This project is designed for backend learning and portfolio purposes. It is not intended for handling real banking transactions or production financial data without additional security, compliance, auditing, and infrastructure requirements.

## 🧪 API Testing

All APIs can be tested using **Postman**.

Recommended testing flow:

```text
1. Register User
       ↓
2. Login
       ↓
3. Copy JWT Token
       ↓
4. Create Account
       ↓
5. Deposit Money
       ↓
6. Check Balance
       ↓
7. Transfer Money
       ↓
8. Check Transaction History
```

## 🔮 Future Improvements

Possible improvements for a production-grade version:

* MongoDB transactions for atomic money transfers
* Idempotency keys for payment requests
* Redis for caching and rate limiting
* Refresh token rotation
* Role-based access control
* API rate limiting
* Request logging
* Audit logs
* Docker containerization
* Automated testing with Jest
* CI/CD using GitHub Actions
* API documentation with Swagger/OpenAPI
* Monitoring and health-check endpoints

## 📈 Learning Outcomes

Through this project, I practiced:

* Designing RESTful APIs
* Authentication and authorization
* JWT implementation
* MongoDB data modeling
* Backend validation
* Middleware architecture
* Transaction processing
* Error handling
* API testing with Postman
* Structuring a Node.js backend application

## 👨‍💻 Author

**Aman Khan**

Backend Engineer(NodeJS) | Node.js | TypeScript | Express.js | Nest.js | Docker | AWS 

---

⭐ If you found this project useful, consider giving the repository a star.
