# ChatApp - Real-Time Chat Application

A full-stack real-time chat app with User and Admin dashboards.

## Tech Stack
- **Frontend**: HTML, CSS, Bootstrap-style custom CSS, JavaScript
- **Backend**: Node.js + Express
- **Database**: MongoDB
- **Real-time**: Socket.io
- **Auth**: JWT

---

## Project Structure
```
chat-app/
├── backend/
│   ├── controllers/     # Business logic
│   ├── middleware/      # JWT auth middleware
│   ├── models/          # Mongoose schemas
│   ├── routes/          # API routes
│   ├── .env             # Environment variables
│   └── server.js        # Entry point
└── frontend/
    ├── css/             # Stylesheets
    ├── js/              # Client-side JS
    ├── index.html       # Login / Register
    ├── chat.html        # User chat dashboard
    └── admin.html       # Admin dashboard
```

---

## Setup & Run

### 1. Install MongoDB
Make sure MongoDB is running locally on port 27017.
- Download: https://www.mongodb.com/try/download/community

### 2. Configure Environment
Edit `backend/.env` if needed:
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/chatapp
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
ADMIN_SECRET=admin_secret_key_2024
```

### 3. Install & Start Backend
```bash
cd chat-app/backend
npm install
npm start
```
Server runs at: http://localhost:5000

### 4. Open Frontend
Open `frontend/index.html` directly in browser, OR visit:
- http://localhost:5000         → Login/Register
- http://localhost:5000/chat    → Chat Dashboard
- http://localhost:5000/admin   → Admin Panel

---

## Create First Admin Account

1. Go to http://localhost:5000/admin
2. Click "Setup" in the sidebar (you'll see the login screen first — skip it by going directly to the setup API)
3. Or use this curl command:

```bash
curl -X POST http://localhost:5000/api/admin/setup \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","email":"admin@chat.com","password":"admin123","adminSecret":"admin_secret_key_2024"}'
```

Then login at `/admin` with:
- Email: admin@chat.com
- Password: admin123
- Admin Secret: admin_secret_key_2024

---

## Features

### User Side
- Register & Login with JWT
- Real-time one-to-one chat via Socket.io
- Online/offline status indicators
- Emoji picker
- Chat history saved in MongoDB
- Search users
- Report users
- Typing indicators
- Toast notifications for new messages
- Responsive mobile-friendly UI

### Admin Side
- Secure admin login with secret key
- Dashboard with live stats (users, messages, reports)
- View, block/unblock, delete users
- View chat history between any two users
- Manage user reports (pending/reviewed/dismissed)
- Create additional admin accounts
