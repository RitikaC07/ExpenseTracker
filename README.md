# Expense Tracker

A full-stack expense tracking application that helps users manage their income and expenses, view financial summaries, and analyze their spending through interactive charts.

## 🚀 Features

- User registration and login
- Secure authentication
- Add, edit, and delete income
- Add, edit, and delete expenses
- Dashboard with financial overview
- Income and expense summaries
- Interactive charts for financial analysis
- Recent transaction history
- Profile image upload
- Responsive user interface

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- Axios
- Recharts
- React Router

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Multer

## 📁 Project Structure

```text
Expense-Tracker/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── server.js
│
├── frontend/
│   └── expense-tracker/
│       ├── public/
│       ├── src/
│       ├── package.json
│       └── vite.config.js
│
├── .gitignore
└── README.md

Installation and Setup
1. Clone the repository
git clone https://github.com/RitikaC07/ExpenseTracker.git
cd ExpenseTracker
2. Setup Backend
cd backend
npm install

Create a .env file inside the backend folder:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

Start the backend:

npm start
3. Setup Frontend

Open another terminal:

cd frontend/expense-tracker
npm install
npm run dev

The frontend will run on the local Vite development server.

🔐 Environment Variables

The .env file is not included in this repository for security reasons.

Add your own MongoDB connection string and JWT secret before running the backend.

📊 Dashboard

The application provides a dashboard where users can view:

Total income
Total expenses
Balance
Recent transactions
Expense trends
Income trends
🔮 Future Improvements
Budget planning and budget alerts
Monthly financial reports
Export transactions as PDF/CSV
Advanced spending analytics
Email notifications
Deployment with a production database