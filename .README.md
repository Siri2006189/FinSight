# 💰 FinSight – AI Personal Finance Dashboard

An AI-powered Personal Finance Dashboard built using the MERN stack. The application enables users to securely manage their income, expenses, budgets, and financial data through a modern, responsive interface.

---

## ✨ Features

- 🔐 Secure User Authentication using JWT
- 📊 Interactive Dashboard
- 💰 Income Management
- 💸 Expense Tracking
- 📅 Budget Planning
- 📈 Financial Overview
- 📱 Responsive Design
- ⚡ RESTful API
- 🗄 MongoDB Database Integration

---

## 🛠 Tech Stack

### Frontend
- Next.js
- React.js
- Tailwind CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### Authentication
- JSON Web Token (JWT)

---

## 📂 Project Structure

```
FinSight
├── client
│   ├── app
│   ├── components
│   ├── public
│   └── package.json
│
├── server
│   ├── config
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── utils
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FinSight.git
```

### Install Backend

```bash
cd server
npm install
npm run dev
```

### Install Frontend

```bash
cd ../client
npm install
npm run dev
```

Open your browser and visit:

```
http://localhost:3000
```

---

## 📦 Environment Variables

Create a `.env` file inside the `server` folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
NODE_ENV=development
```

---

## 📌 Future Enhancements

- AI-powered expense prediction
- Email notifications
- Monthly financial reports
- Data export (PDF/Excel)
- Dark mode
- Charts and analytics improvements

