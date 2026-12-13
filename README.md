# MySubscriptions – Subscription Tracker System

MySubscriptions is a full-stack subscription management and spend-analytics platform built with **Next.js, TypeScript, Express.js, MongoDB, and Firebase Auth**. It helps users organize recurring subscriptions, monitor renewal alerts, and analyze monthly/annual spending from a responsive dashboard.

## Features
- **Authentication & Security:** User registration/login with Firebase Auth, JWT authentication, protected routes, and `bcryptjs` password hashing.
- **Subscription Management:** Create, edit, search, filter, and track active subscriptions with renewal dates and categories.
- **Dashboard & Spend Analytics:** Interactive Chart.js spending visualizations, MongoDB aggregation-based monthly/annual forecasts, and Nodemailer renewal alert support.

## Tech Stack
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, Chart.js, Framer Motion, Axios, Firebase Auth
- **Backend:** Node.js, Express.js, MongoDB, Mongoose, Firebase Admin, JWT (`jsonwebtoken`), `bcryptjs`, Nodemailer

## Project Structure
```text
subscription-tracker-system/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── seed/
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── context/
│   │   └── lib/
│   ├── next.config.ts
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

## API Endpoints
| Route Prefix | Purpose |
| :--- | :--- |
| `/api/auth` | User registration, login, and authentication flows |
| `/api/subscriptions` | CRUD operations and spend analytics for user subscriptions |
| `/api/users` | User profile and account preferences |

## Running Locally

### 1. Clone the Repository
```bash
git clone https://github.com/heyyitsdhairya/subscription-tracker-system.git
cd subscription-tracker-system
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a `.env` file inside `backend/`:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```
Start the backend server (`http://localhost:5000`):
```bash
npm run dev
```

### 3. Frontend Setup
Open a new terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.

## Author
**Dhairya Shah** · [Portfolio](https://heyyitsdhairya.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/dhairyashah09)
