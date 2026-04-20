# Queue-less Cafeteria System

A minimal, fast, and efficient web application that eliminates physical queues in cafeterias by enabling users to place orders in advance and pick them up when ready.

---

## 🚀 Overview

This project solves a common real-world problem: **long waiting lines in cafeterias and restaurants**.
Instead of standing in queues, users can:

* Browse the menu
* Place orders quickly
* Get a pickup time
* Receive notification when food is ready

The system focuses on **simplicity, speed, and efficiency**, avoiding unnecessary features.

---

## 🎯 Key Features

### 👤 User Side

* Simple menu (name, image, price)
* Quick add-to-cart and order placement
* Pickup time selection (e.g., 10–20 minutes)
* Unique order token (e.g., #A102)
* Order status tracking (Preparing → Ready → Completed)
* Notification when order is ready

---

### 🍳 Kitchen Dashboard

* View incoming orders
* Update order status (Preparing / Ready)
* Clean and minimal interface

---

### ⚙️ Admin Panel

* Add / remove menu items
* Update prices
* Toggle item availability

---

## 🔄 User Flow

1. User opens the app
2. Selects items from menu
3. Chooses pickup time
4. Places order
5. Receives token
6. Gets notified when ready
7. Picks up order

⏱️ Total interaction time: under 1 minute

---

## 🧠 Why This Project?

* Solves a real-world problem
* Improves service speed and efficiency
* Reduces human error in order taking
* Demonstrates full-stack development skills
* Focuses on clean UX and system design

---

## 🛠️ Tech Stack

* **Frontend:** React
* **Backend:** Node.js, Express
* **Database:** MongoDB
* **Real-time Updates:** Socket.io

---

## 🗂️ Project Structure

```
mern-app/
│
├── client/                # React frontend
│   ├── public/
│   └── src/
│       ├── assets/        # images, icons, styles
│       ├── components/    # reusable UI components
│       │   ├── common/
│       │   └── layout/
│       │       ├── Navbar.jsx
│       │       └── Footer.jsx
│       │
│       ├── pages/         # route-based pages
│       │   ├── Home.jsx
│       │   ├── Login.jsx
│       │   ├── Register.jsx
│       │   ├── Dashboard.jsx
│       │   └── NotFound.jsx
│       │
│       ├── routes/        # route config
│       │   ├── AppRoutes.jsx
│       │   └── PrivateRoute.jsx
│       │
│       ├── services/      # API calls (axios/fetch)
│       │   └── api.js
│       │
│       ├── hooks/         # custom hooks
│       │
│       ├── context/       # global state (auth, etc.)
│       │   └── AuthContext.jsx
│       │
│       ├── utils/         # helper functions
│       │
│       ├── App.jsx        # main app
│       └── main.jsx       # entry point
│
├── server/                # Node.js backend
│   ├── config/            # DB config
│   │   └── db.js
│   │
│   ├── controllers/       # business logic
│   │   └── authController.js
│   │
│   ├── models/            # Mongoose schemas
│   │   └── User.js
│   │
│   ├── routes/            # API routes
│   │   └── authRoutes.js
│   │
│   ├── middleware/        # auth middleware
│   │   └── authMiddleware.js
│   │
│   ├── utils/             # helpers
│   │
│   ├── app.js             # express app
│   └── server.js          # entry point
│
├── .env
├── package.json
└── README.md

```

---

## 🧩 Database Schema (Simplified)

### Users

```
{
  _id,
  name
}
```

### Menu

```
{
  _id,
  name,
  price,
  available
}
```

### Orders

```
{
  _id,
  items: [],
  status: "preparing" | "ready" | "completed",
  token,
  pickupTime,
  createdAt
}
```

---

## ⚡ Core Design Principles

* Minimal UI (no clutter)
* Fast interactions
* Clear user flow
* No unnecessary features
* Focus on performance and usability

---

## 🚫 Excluded Features

To keep the system simple and efficient:

* No chat system
* No reviews or ratings
* No social features
* No complex customization

---

## 📦 Installation & Setup

### 1. Clone the repository

```
git clone https://github.com/your-username/queue-less-cafeteria.git
cd queue-less-cafeteria
```

### 2. Install dependencies

```
# for backend
cd server
npm install

# for frontend
cd ../client
npm install
```

### 3. Environment Variables

Create a `.env` file in the server directory:

```
MONGO_URI=your_mongodb_connection
PORT=5000
```

### 4. Run the project

```
# backend
cd server
npm run dev

# frontend
cd client
npm start
```

---

## 🌍 Future Improvements (inshaAllah)

* Real-time updates with WebSockets
* Payment integration
* Analytics dashboard for admin

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Author

**Saad Ferozee**
Frontend / MERN Developer

* LinkedIn: https://www.linkedin.com/in/saadferozee
* GitHub: https://github.com/saadferozee

---
