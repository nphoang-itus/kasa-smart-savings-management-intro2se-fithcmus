# KASA Smart Savings Management

This repository contains the source code for **KASA Smart Savings Management**, a course project for the subject **Introduction to Software Engineering** at FIT@HCMUS.

## Project Overview

KASA is a web-based application designed to manage savings accounts, supporting features such as account creation, deposits, withdrawals, reporting, and regulations management. The system demonstrates the application of software engineering principles, including modular design, testing, and role-based access control.

## Tech Stack

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&amp;logo=vite&amp;logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0B4F6C?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=38BDF8">
  <br>
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-417E38?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-222222?style=for-the-badge&amp;logo=express&amp;logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-153E35?style=for-the-badge&amp;logo=supabase&amp;logoColor=3ECF8E">
  <img alt="JSON Web Tokens" src="https://img.shields.io/badge/JSON%20Web%20Tokens-343447?style=for-the-badge&amp;logo=jsonwebtokens&amp;logoColor=white">
  <br>
  <img alt="Jest" src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&amp;logo=jest&amp;logoColor=white">
  <img alt="Testing Library" src="https://img.shields.io/badge/Testing%20Library-E33332?style=for-the-badge&amp;logo=testinglibrary&amp;logoColor=white">
</p>

**Deployment:** Vercel for the frontend and Amazon EC2 for the backend.

## Features

- User authentication and role-based access (Teller, Accountant, Admin)
- Open, deposit, and withdraw savings accounts
- Customer and account search
- Daily and monthly financial reports
- Regulation management for savings products
- Responsive UI and error handling

## How to Run Locally

1. **Clone the repository:**
   ```sh
   https://github.com/nphoang-itus/KASA_SmartSavingsManagement.git
   cd KASA_SmartSavingsManagement
   ```

2. **Install dependencies for frontend and backend:**
   ```sh
   cd frontend
   npm install
   cd ../backend
   npm install
   ```

3. **Start the backend server:**
   ```sh
   npm run dev
   ```

4. **Start the frontend:**
   ```sh
   cd ../frontend
   npm run dev
   ```

5. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Project Structure

```txt
├── backend/                        # Backend source code (Node.js, Express)
│   ├── src/
│   │   ├── config/                 # Configuration files (DB, Swagger)
│   │   ├── controllers/            # Route handlers (business logic)
│   │   ├── middleware/             # Express middlewares (auth, validation, logger)
│   │   ├── models/                 # Data models (ORM/DB schema)
│   │   ├── repositories/           # Data access layer (DB queries)
│   │   ├── routers/                # API route definitions
│   │   ├── services/               # Business logic/services
│   │   └── utils/                  # Utility/helper functions
│   ├── tests/                      # Unit & integration tests for backend
│   ├── app.js                      # Main Express app entry point
│   ├── package.json                # Backend dependencies & scripts
│   └── ...                         # Other backend config files
├── frontend/                       # Frontend source code (React)
│   ├── public/                     # Static assets (favicon, svg, etc.)
│   ├── src/
│   │   ├── api/                    # API client functions
│   │   ├── assets/                 # Images, vectors, etc.
│   │   ├── components/             # Reusable React components
│   │   ├── config/                 # Frontend config (env, constants)
│   │   ├── constants/              # Constant values (roles, messages)
│   │   ├── contexts/               # React context providers
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── mocks/                  # Mock data & adapters for testing/dev
│   │   ├── pages/                  # Page-level React components (routes)
│   │   ├── services/               # Business logic/services (frontend)
│   │   ├── styles/                 # CSS files
│   │   ├── utils/                  # Utility/helper functions
│   │   ├── App.jsx                 # Main React app component
│   │   └── main.jsx                # React entry point
│   ├── tests/                      # Frontend unit/component/integration tests
│   ├── package.json                # Frontend dependencies & scripts
│   └── ...                         # Other frontend config files
├── LICENSE                         # Project license
├── package.json                    # Root dependencies & scripts (if any)
└── README.md                       # Project documentation
```

## Authors

| Student ID | Name                    |
|------------|-------------------------|
| 23120242   | Nguyễn Văn Bình Dương   |
| 23120252   | Nguyễn Phúc Hậu         |
| 23120255   | Lê Tấn Hiệp             |
| 23120262   | Tống Dương Thái Hoà     |
| 23120264   | Nguyễn Phúc Hoàng       |
