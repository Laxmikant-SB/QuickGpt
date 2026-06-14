<div align="center">

# 🤖 QuickGPT
### Your Personal AI Companion — Full-Stack MERN AI Chat & Image Platform

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)](https://jwt.io/)
[![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

🌐 **[Live Demo →](https://quick-gpt-tawny-three.vercel.app/)**

</div>

---

## 📌 About This Project

**QuickGPT** is a full-stack AI-powered assistant built with the **MERN stack** (MongoDB, Express, React, Node.js). Users can chat with an AI, generate creative text, create stunning AI images, and manage credits — all inside one sleek, modern application.

- ⚡ **Powered by Google Gemini AI** — delivers context-aware, human-like conversations.
- 🎨 **Integrated with ImageKit** — turns prompts into high-quality AI-generated images.
- 💳 **Stripe Payments** — users can purchase credits securely and instantly.
- 🌍 **Deployed on Vercel** — fast, scalable, and accessible anywhere.

The frontend and backend are deployed separately on **Vercel**, with **MongoDB Atlas** as the cloud database.

---

## 📸 Screenshots

| 🔐 Login Page | 🏠 Homepage |
|---|---|
| *Add screenshot here* | *Add screenshot here* |

| 💬 AI Chat Interface | 🎨 AI Image Generator |
|---|---|
| *Add screenshot here* | *Add screenshot here* |

| 💰 Credit Plans | 💳 Stripe Checkout |
|---|---|
| *Add screenshot here* | *Add screenshot here* |

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 Authentication | Secure JWT-based user registration & login |
| 💬 AI Chatbot | Context-aware conversations powered by Google Gemini AI |
| 🎨 AI Image Generation | Generate high-quality images from text prompts via ImageKit |
| 💳 Stripe Payments | Purchase credits securely with Stripe Checkout |
| 📊 Credit Management | Track & spend credits for chat and image requests |
| 📱 Responsive UI | Mobile-first design built with React + Tailwind CSS |

---

## 🏗️ Tech Stack

### Application
- **Frontend:** React, React Router, Vite, Tailwind CSS, Axios, Context API
- **Backend:** Node.js, Express.js, JWT Authentication
- **Database:** MongoDB Atlas (Cloud) with Mongoose
- **AI Engine:** Google Gemini AI
- **Image Generation:** ImageKit
- **Payments:** Stripe

### Deployment
| Layer | Platform |
|---|---|
| 🎨 Frontend | Vercel |
| ⚙️ Backend | Vercel |
| 🗄️ Database | MongoDB Atlas |

---

## 📁 Project Structure

```
QuickGpt/
│
├── client/             # React Frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   └── package.json
│
├── server/             # Node + Express Backend
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── configs/
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started (Local Development)

### Prerequisites
- Node.js v18+
- MongoDB Atlas account
- Google Gemini API key
- ImageKit account
- Stripe account

### 1. Clone the repository
```bash
git clone https://github.com/Laxmikant-SB/QuickGpt.git
cd QuickGpt
```

### 2. Install dependencies

**Frontend**
```bash
cd client
npm install
```

**Backend**
```bash
cd ../server
npm install
```

### 3. Set up environment variables

**`server/.env`**
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
PORT=4000
```

**`client/.env`**
```env
VITE_BACKEND_URL=http://localhost:4000
```

### 4. Run the app

**Start Backend**
```bash
cd server
npm run dev
```

**Start Frontend**
```bash
cd client
npm run dev
```

Visit **http://localhost:5173** 🎉

---

## 📦 Build for Production

```bash
cd client
npm run build
```

This generates a production-ready build inside the `dist` folder.

---

## 🔗 API Endpoints

### Auth Routes
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |

### Chat Routes
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/chat` | Get all chats for logged-in user |
| POST | `/api/chat/create` | Create a new chat |
| POST | `/api/message/text` | Send a text message to Gemini AI |
| POST | `/api/message/image` | Generate an AI image via ImageKit |

### Credit & Payment Routes
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/credit/plans` | Get available credit plans |
| POST | `/api/credit/purchase` | Initiate a Stripe checkout session |
| POST | `/api/credit/webhook` | Stripe webhook to update credits after payment |

---

## 🛡️ Authentication Flow

1. User logs in → Backend generates a JWT
2. Frontend stores the token in `localStorage`
3. The token is sent in the header of every protected request
4. Credit-based routes (chat & image) verify and deduct credits before processing the request

---

## ✨ Future Enhancements

- 🗣️ Voice-based chat input
- 📂 Chat history export & sharing
- 🌓 Dark/Light theme toggle
- 🧠 Support for multiple AI models
- 📊 Admin dashboard for usage analytics

---

## 👨‍💻 Author

**Laxmikant Babaleshwar**
GitHub: [@Laxmikant-SB](https://github.com/Laxmikant-SB)

---

## 📄 License

This project is open source and available for learning and personal use.
