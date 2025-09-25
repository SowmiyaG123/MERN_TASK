# Simple Dashboard Application

A full-stack dashboard application built with **React.js (frontend)** and **Node.js + Express (backend)**.  
This project was developed as part of an assessment task to demonstrate API integration, UI design, and full-stack development skills.

---

## 🚀 Features

### Backend (Node.js + Express)

- Runs on **port 5000**
- Endpoint `/api/users` fetches user data from the public API  
    [https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)
- Returns only the **first 5 users**

### Frontend (React.js)

- **Header**
    - Title: _My Dashboard_
    - Displays today’s date dynamically
- **Statistics Cards**
    - Total Users (fetched from backend)
    - Completed Tasks (static = 12)
    - Pending Tasks (static = 5)
- **User Table**
    - Fetches data from `/api/users`
    - Displays columns: Name, Email, Phone, Company
- **Task List**
    - Fetches tasks from [https://jsonplaceholder.typicode.com/todos?\_limit=5](https://jsonplaceholder.typicode.com/todos?_limit=5)
    - Displays 5 tasks with ability to mark as completed (UI only)

### Styling

- Clean, simple UI with **inline CSS**

---

## 🛠️ Tech Stack

- **Frontend:** React.js
- **Backend:** Node.js, Express
- **API:** JSONPlaceholder

---

## 📂 Project Structure

MERN_TASK/
│
├── backend/
│ ├── server.js # Express server code
│ └── package.json # Backend dependencies
│
├── frontend/
│ ├── src/
│ │ ├── App.js # Main dashboard UI
│ │ └── index.js
│ └── package.json # Frontend dependencies
│
└── README.md # Project documentation

## ⚡ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/simple-dashboard.git
cd simple-dashboard

2. Setup Backend
cd backend
npm install
node server.js
Backend runs on 👉 http://localhost:5000

3. Setup Frontend
cd ../frontend
npm install
npm start
cd ../frontend
npm install
npm start

Screenshots
```
<img width="1888" height="875" alt="Screenshot 2025-09-25 123235" src="https://github.com/user-attachments/assets/7345a5d2-f556-4593-af73-b9569e7f8c19" />
<img width="1871" height="906" alt="Screenshot 2025-09-25 123249" src="https://github.com/user-attachments/assets/ec377306-4595-4351-8662-5298adcb7205" />
