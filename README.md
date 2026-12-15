# BookSwap — Online Book Marketplace

**BookSwap** is a full-stack, responsive peer-to-peer book marketplace built with **React, Tailwind CSS, Node.js, Express.js, MongoDB (Mongoose), Cloudinary, and Socket.IO**. Readers, students, and book lovers can list books for sale, discover local books across 8 curated genres, save favorites to their wishlist, send price offers, and chat in real time.

---

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, React Router v6, Lucide React, Axios, Socket.IO Client
- **Backend:** Node.js, Express.js, Socket.IO, Helmet, Express Rate Limit, Multer
- **Database:** MongoDB with Mongoose ODM (`User`, `Book`, `Conversation`, `Message`, `Wishlist`, `ContactMessage`)
- **Authentication:** JWT (`jsonwebtoken`) + `bcryptjs` password hashing
- **Image Hosting:** Cloudinary (`cloudinary` SDK v2) with local `/uploads` development fallback when Cloudinary credentials are not set

---

## Project Architecture

```text
Bookswap/
├── .env.example
├── package.json
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── server.js
│   ├── src/
│   │   ├── app.js
│   │   ├── config/ (db.js, cloudinary.js)
│   │   ├── constants/ (bookConstants.js)
│   │   ├── controllers/ (auth, book, chat, wishlist, user, contact)
│   │   ├── middleware/ (authMiddleware, errorMiddleware, uploadMiddleware)
│   │   ├── models/ (User, Book, Conversation, Message, Wishlist, ContactMessage)
│   │   ├── routes/ (auth, book, chat, wishlist, user, contact)
│   │   ├── seeds/ (seed.js)
│   │   ├── socket/ (socketHandler.js, presenceStore.js)
│   │   └── utils/ (AppError.js, generateToken.js, seedData.js)
│   └── tests/ (api.test.js)
└── frontend/
    ├── .env.example
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    ├── vite.config.js
    └── src/
        ├── App.jsx
        ├── constants/ (books.js)
        ├── context/ (AuthContext, SocketContext, WishlistContext, ToastContext)
        ├── services/ (api.js)
        ├── components/ (common, layout, books, chat)
        └── pages/ (Home, Books, BookDetails, SellBook, EditBook, Messages, Dashboard, Wishlist, Login, SignUp, ForgotPassword, About, Contact, Privacy, Terms, NotFound)
```

---

## Setup Instructions

### 1. Prerequisites
- **Node.js** v18+ and **npm**
- **MongoDB** (Local MongoDB Community Server or free MongoDB Atlas cluster)
- **Cloudinary** account (optional for local dev; required for production cloud image hosting)

### 2. MongoDB Setup
- **Option A — Local MongoDB:**
  1. Install MongoDB Community Server and start `mongod` on `127.0.0.1:27017`.
  2. Set `MONGO_URI=mongodb://127.0.0.1:27017/bookswap` in `backend/.env`.
- **Option B — MongoDB Atlas:**
  1. Create a free cluster at [mongodb.com/atlas](https://www.mongodb.com/atlas).
  2. Create a database user and whitelist your IP.
  3. Copy the connection string into `MONGO_URI` in `backend/.env`.

### 3. Cloudinary Setup
1. Sign up for a free account at [cloudinary.com](https://cloudinary.com).
2. From the Cloudinary Dashboard, copy your **Cloud Name**, **API Key**, and **API Secret**.
3. Paste them into `backend/.env`:
   ```env
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```
   *(In `development` mode, if placeholders are left unchanged, uploaded images automatically fall back to `backend/uploads/` so you can test immediately.)*

### 4. Installation Commands
```bash
# 1. Install dependencies for both backend and frontend
npm run install:all

# 2. Configure environment variables
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```
Update `JWT_SECRET`, `MONGO_URI`, and Cloudinary keys in `backend/.env`.

### 5. Running the Application Locally
```bash
# Terminal 1: Start Express + Socket.IO backend (auto-seeds demo books if DB is empty)
npm run dev:backend

# Terminal 2: Start Vite React frontend (http://localhost:5173)
npm run dev:frontend
```

Optional standalone seed command:
```bash
npm run seed
```

### 6. Running Automated Tests
```bash
npm run test:backend
npm run build:frontend
```

---

## Backend API Endpoints

| Group | Method & Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| **Health** | `GET /api/health` | Public | Server health check |
| **Auth** | `POST /api/auth/register` | Public | Register user (supports optional `profilePicture` upload) |
| **Auth** | `POST /api/auth/login` | Public | Login with email, password, and `rememberMe` |
| **Auth** | `GET /api/auth/me` | JWT | Get authenticated user profile |
| **Auth** | `POST /api/auth/forgot-password` | Public | Generate password reset token |
| **Auth** | `POST /api/auth/reset-password/:token` | Public | Reset password using token |
| **Books** | `GET /api/books` | Public | Search, filter (`category`, `condition`, `minPrice`, `maxPrice`, `listingType`), sort, paginate |
| **Books** | `GET /api/books/stats` | Public | Category counts & marketplace totals |
| **Books** | `GET /api/books/my-listings` | JWT | Get listings created by current user |
| **Books** | `GET /api/books/:id` | Optional | Get book details + safe seller profile |
| **Books** | `POST /api/books` | JWT | Create listing with 1–6 uploaded images |
| **Books** | `PUT /api/books/:id` | JWT (Owner) | Update listing fields & images |
| **Books** | `PATCH /api/books/:id/status` | JWT (Owner) | Mark listing `Available`, `Sold`, or `Reserved` |
| **Books** | `DELETE /api/books/:id` | JWT (Owner) | Delete listing & clean up assets/wishlist |
| **Wishlist** | `GET /api/wishlist` | JWT | List user's saved books |
| **Wishlist** | `POST /api/wishlist/toggle/:bookId` | JWT | Add/remove book from wishlist |
| **Wishlist** | `DELETE /api/wishlist/:bookId` | JWT | Remove book from wishlist |
| **Chat** | `GET /api/chat/conversations` | JWT | List conversations (`?role=all|buying|selling`) |
| **Chat** | `POST /api/chat/conversations` | JWT | Start/open book conversation (blocks self-chat) + optional offer |
| **Chat** | `GET /api/chat/conversations/:id/messages` | JWT | Fetch messages & mark unread messages as read |
| **Chat** | `POST /api/chat/conversations/:id/messages` | JWT | Send text/offer message & broadcast via Socket.IO |
| **Chat** | `GET /api/chat/unread-count` | JWT | Total unread messages count |
| **Users** | `PUT /api/users/profile` | JWT | Edit profile & avatar |
| **Users** | `PUT /api/users/change-password` | JWT | Change password |
| **Contact** | `POST /api/contact` | Public | Submit contact inquiry |
