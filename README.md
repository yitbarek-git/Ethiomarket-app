# 🇪🇹 EthioMarket  
👉 https://ethiomarket-com.onrender.com/
**EthioMarket** is a full-stack web application designed to deliver a practical marketplace experience for users in Ethiopia.

The project is developed by **Yitbarek K.** as a software engineering project focused on demonstrating how modern frontend interfaces, backend services, REST APIs, and relational databases work together in a production-oriented architecture.

## 🚀 Project Overview

EthioMarket integrates a modern web frontend with a backend REST API and a MySQL database.

The application is designed to demonstrate:

- User-facing interfaces and experiences
- Product data management
- Backend business logic
- RESTful API design
- Database operations and data integrity
- Authentication and application security
- Responsive web design

## 🛠️ Tech Stack

### Frontend

- React
- JavaScript
- HTML5
- CSS3

### Backend

- Node.js
- Express.js
- TypeScript
- REST API

### Database

- MySQL

### Development Tools

- Git & GitHub
- VS Code
- npm

## 📁 Project Structure

```text
Ethiomarket/
├── src/
│   ├── components/
│   ├── pages/
│   └── ...
├── server.ts
├── package.json
├── package-lock.json
├── .env.example
└── README.md
```

The project follows a clear separation of concerns between frontend functionality, backend logic, and database operations, making the application easier to maintain and extend.

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yitbarek-git/market-com.git
cd market-com
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file based on `.env.example`.

Add your local MySQL configuration and other required environment variables.

> **Security:** Never commit your real `.env` file, database passwords, API keys, or other secrets to GitHub.

### 4. Set up MySQL

Create the required database and tables using the project's database/schema files.

### 5. Start the application

Run the project's development server:

```bash
npm run dev
```

## 🎯 Professional Relevance

This project demonstrates practical full-stack development concepts, including:

- Frontend-to-backend communication
- REST API design and consumption
- Request and response handling with Express
- TypeScript development on the server
- Relational data modeling with MySQL
- Separation between application layers
- Environment configuration and secrets management
- Git and GitHub workflows

## 🔮 Future Improvements

Planned enhancements include:

- User authentication and authorization
- Product search and filtering
- Product categories
- Shopping cart functionality
- Image uploads
- User profiles
- Admin dashboard
- Chapa online payments (requires merchant configuration and test-mode validation)
- Enhanced security and validation
- Production deployment and optimization

## 📊 Project Status

| Area          | Status      |
| ------------- | ----------- |
| Frontend      | In Progress |
| Backend API   | In Progress |
| Database      | In Progress |
| Documentation | Complete    |
| Deployment    | Planned     |

## 👨‍💻 Developer

**Yitbarek K.**

Software Engineering Student | Full-Stack Developer | Content Creator

I build practical web applications, automation solutions, and digital products while documenting my software engineering journey.

### 🔗 Connect

- GitHub: [Yitbarek-git](https://github.com/yitbarek-git)
- LinkedIn: [Yitbarek K.](https://www.linkedin.com/in/yitbarekk/)

## 🤝 Contribution

EthioMarket is an evolving project and welcomes constructive feedback and collaboration.

To contribute:

1. Fork the repository
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push the branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a Pull Request

Please follow the existing project structure and coding conventions.

## 📄 License

This project is currently intended for educational and portfolio purposes.

For commercial use or collaboration inquiries, please contact the developer directly.

---

⭐ **EthioMarket** is an ongoing software engineering project focused on learning, building, and improving through real-world development.

## Chapa payments

Checkout uses Chapa API v2 Hosted Checkout. The server calculates order totals from current product records, creates a unique merchant reference, initializes checkout with an idempotency key, and redirects the customer to Chapa. A return redirect only prompts server verification. Orders are marked paid only after Chapa's verification API confirms the merchant reference, ETB currency, and exact amount.

Configure `CHAPA_SECRET_KEY` with a Chapa test private key during development, `CHAPA_BASE_URL` as `https://api.chapa.global/v2`, and `CHAPA_RETURN_URL` as the externally reachable `/api/payments/chapa/return` URL. Configure a payment webhook in the Chapa Dashboard to POST to `/api/payments/chapa/webhook` with Signature authentication, then set the signing value as `CHAPA_WEBHOOK_SECRET`. The webhook validates the raw request body using `x-chapa-signature` before independently verifying the payment.

Chapa API v2 does not use `callback_url`. Its documented flow uses `return_url` for customer navigation and authenticated webhooks for asynchronous updates. Public HTTPS is required for webhook delivery. Test-mode Chapa credentials are required to validate live provider behavior. Keep private keys on the server.

MySQL startup upgrades existing orders with payment reference, currency, state, and timestamp columns. Back up the database before production deployment. Embedded JSON fallback storage is not durable or concurrency-safe and must not be used for production payments. Set a long random `SESSION_SECRET` before production.

The development server is `npm run dev`. Run `npm run lint` for TypeScript checks and `npm run build` for production assets.
