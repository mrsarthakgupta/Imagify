# ✨ Imagify - AI Transforming Your Images Magically ✨

<div align="center">

<img src="client/public/favicon.svg" alt="Imagify Logo" width="180"/>

> 🎨 Where Creativity Meets Technology

[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?style=for-the-badge\&logo=react\&logoColor=white\&labelColor=20232A)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2.0-646CFF?style=for-the-badge\&logo=vite\&logoColor=white\&labelColor=20232A)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.0.15-38B2AC?style=for-the-badge\&logo=tailwind-css\&logoColor=white\&labelColor=20232A)](https://tailwindcss.com/)
[![Express.js](https://img.shields.io/badge/Express-4.18.0-000000?style=for-the-badge\&logo=express\&logoColor=white)](https://expressjs.com/)

</div>

---

## ✨ Features

* 🚀 **Fast AI Image Generation**
* 📱 **Responsive & Modern UI**
* 🔒 **Secure Processing**
* 💡 **AI-Powered Transformations**

---

## 🚀 Quick Start

### **Prerequisites**

* Node.js (v18+)
* npm (v9+)
* Git

### **1. Clone the Repository**

```bash
git clone <your-repo-url>
cd imagify
```

### **2. Backend Setup**

```bash
cd server
npm install

touch .env
```

### **Add This Inside `.env`:**

```
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLIPDROP_API=your_clipdrop_api_key
```

### **Start Backend**

```bash
npm run server
```

#### **Backend Environment Variables Explained**

| Variable       | Description                    |
| -------------- | ------------------------------ |
| `PORT`         | Server Port                    |
| `MONGODB_URI`  | Your MongoDB Connection String |
| `JWT_SECRET`   | Secret for JWT Authentication  |
| `CLIPDROP_API` | ClipDrop AI API Key            |

---

### **3. Frontend Setup**

```bash
cd ../client
npm install

touch .env
```

### **Add This Inside `client/.env`:**

```
VITE_BACKEND_URL=http://localhost:5000
```

### **Start Frontend**

```bash
npm run dev
```

#### **Frontend Environment Variable Explained**

| Variable           | Description             |
| ------------------ | ----------------------- |
| `VITE_BACKEND_URL` | URL of your Backend API |

---

## 🌐 Deployment

### **Live Links**

* **Frontend (Vercel):** [https://imagify-blue-psi.vercel.app](https://imagify-blue-psi.vercel.app)
* **Backend (Render):** [https://imagify-ai4t.onrender.com](https://imagify-ai4t.onrender.com)

### **Frontend (Vercel)**

* Deploy `/client` folder
* Build Command: `npm run build`
* Output Directory: `dist`
* Add env var `VITE_BACKEND_URL=<your-render-api-url>`

### **Backend (Render)**

* Deploy `/server` folder
* Build Command: `npm install`
* Start Command: `npm start`
* Add all backend `.env` variables

---

## 🛠️ Tech Stack

<div align="center">

### **Frontend**

React • Vite • TailwindCSS • React Router • Axios

### **Backend**

Node.js • Express.js • MongoDB • JWT • ClipDrop API

</div>

---

## 🤝 Contributing

1. Fork the repository
2. Create your branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the **MIT License**.

---

## 🙏 Acknowledgment

* Heroicons
* TailwindCSS
* ClipDrop API
* React Community

---

<div align="center">

### Contributed with ❤️ by **Sarthak Gupta**

</div>
