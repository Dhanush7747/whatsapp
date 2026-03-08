# WhatsApp Clone - Full-Stack Real-Time Chat Application

A feature-rich WhatsApp-like chat application built with React, Node.js, MongoDB, and Socket.io.

## Features

- **Authentication** — Register/Login with JWT, bcrypt password hashing
- **Real-time Messaging** — Socket.io for instant message delivery
- **One-to-One & Group Chat** — Create groups, add/remove members
- **Media Sharing** — Images, videos, documents, and voice messages
- **Read Receipts** — Single tick, double tick, blue tick indicators
- **Typing Indicators** — Real-time "is typing..." status
- **Online/Offline Status** — Live presence with last seen timestamps
- **User Profiles** — Photo upload, status message
- **Search** — Search users, chats, and messages
- **Emoji Picker** — Built-in emoji selector
- **Dark Mode** — Toggle between light and dark themes
- **Message Actions** — Delete and forward messages
- **Browser Notifications** — Push notifications for new messages
- **Rate Limiting** — API protection against abuse
- **E2E Encryption Simulation** — XOR-based encryption demo

## Tech Stack

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Frontend  | React 18, Tailwind CSS 3, Vite 5  |
| Backend   | Node.js, Express 4                |
| Database  | MongoDB, Mongoose 8               |
| Real-time | Socket.io 4                       |
| Auth      | JWT, bcryptjs                     |
| Storage   | Cloudinary (optional)             |

## Prerequisites

- **Node.js** v18+
- **MongoDB** running locally or a MongoDB Atlas connection string
- **Cloudinary** account (optional — for media uploads)

## Setup & Run

### 1. Clone / navigate to the project

```bash
cd e:\whatsapp
```

### 2. Install backend dependencies

```bash
cd server
npm install
```

### 3. Configure environment variables

Edit `server/.env`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/whatsapp-clone
JWT_SECRET=your_secret_key_here
JWT_EXPIRE=30d
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
CLIENT_URL=http://localhost:5173
```

### 4. Start the backend server

```bash
cd server
npm start
```

Server runs on `http://localhost:5000`.

### 5. Install frontend dependencies

```bash
cd client
npm install
```

### 6. Start the frontend dev server

```bash
cd client
npm run dev
```

App opens at `http://localhost:5173`.

### 7. Test the app

1. Open `http://localhost:5173` in **two browser tabs** (or use incognito for the second)
2. **Register** two different accounts
3. **Login** with each account in separate tabs
4. Search for the other user and start chatting!

## Project Structure

```
whatsapp/
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/        # UI components
│   │   │   ├── ChatWindow.jsx
│   │   │   ├── ForwardModal.jsx
│   │   │   ├── GroupModal.jsx
│   │   │   ├── MessageBubble.jsx
│   │   │   ├── MessageInput.jsx
│   │   │   ├── ProfilePanel.jsx
│   │   │   └── Sidebar.jsx
│   │   ├── context/           # React contexts
│   │   │   ├── AuthContext.jsx
│   │   │   ├── ChatContext.jsx
│   │   │   └── SocketContext.jsx
│   │   ├── pages/             # Page components
│   │   │   ├── Chat.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Register.jsx
│   │   ├── utils/             # Utilities
│   │   │   ├── api.js
│   │   │   ├── encryption.js
│   │   │   └── helpers.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
├── server/                    # Node.js backend
│   ├── config/
│   │   ├── cloudinary.js
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── chatController.js
│   │   ├── messageController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── rateLimiter.js
│   ├── models/
│   │   ├── Chat.js
│   │   ├── Message.js
│   │   └── User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── chatRoutes.js
│   │   ├── messageRoutes.js
│   │   └── userRoutes.js
│   ├── socket/
│   │   └── socketHandler.js
│   ├── .env
│   ├── index.js
│   └── package.json
└── README.md
```

## API Endpoints

### Auth
| Method | Endpoint           | Description       |
|--------|--------------------|--------------------|
| POST   | /api/auth/register | Register new user |
| POST   | /api/auth/login    | Login user        |

### Users
| Method | Endpoint               | Description          |
|--------|------------------------|----------------------|
| GET    | /api/users/profile     | Get user profile     |
| PUT    | /api/users/profile     | Update name/status   |
| PUT    | /api/users/profile-pic | Upload profile photo |
| GET    | /api/users/search?q=   | Search users         |

### Chats
| Method | Endpoint                  | Description         |
|--------|---------------------------|---------------------|
| POST   | /api/chats                | Access/create chat  |
| GET    | /api/chats                | Get all user chats  |
| POST   | /api/chats/group          | Create group        |
| PUT    | /api/chats/group/rename   | Rename group        |
| PUT    | /api/chats/group/add      | Add member          |
| PUT    | /api/chats/group/remove   | Remove member       |

### Messages
| Method | Endpoint                         | Description       |
|--------|----------------------------------|-------------------|
| POST   | /api/messages                    | Send message      |
| GET    | /api/messages/:chatId            | Get messages      |
| PUT    | /api/messages/:messageId/read    | Mark as read      |
| PUT    | /api/messages/read-all/:chatId   | Mark all read     |
| DELETE | /api/messages/:messageId         | Delete message    |
| POST   | /api/messages/forward            | Forward message   |
| GET    | /api/messages/search/:chatId?q=  | Search messages   |

## Socket.io Events

| Event              | Direction       | Description                    |
|--------------------|-----------------|--------------------------------|
| setup              | Client → Server | User connects                  |
| join chat          | Client → Server | Join chat room                 |
| new message        | Client → Server | Send new message               |
| typing             | Client → Server | User is typing                 |
| stop typing        | Client → Server | User stopped typing            |
| message read       | Client → Server | Message read by user           |
| message received   | Server → Client | New message notification       |
| user online        | Server → Client | User came online               |
| user offline       | Server → Client | User went offline              |
| online users       | Server → Client | List of online users           |
| message deleted    | Both            | Message was deleted            |
