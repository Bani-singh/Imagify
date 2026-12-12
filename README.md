 
# 🎨 Imagify – AI Image Generation SaaS

Imagify is an AI-powered image generation SaaS web application built using the MERN stack. It allows users to generate high-quality images from text prompts using the **Clipdrop API**. The application also provides secure user authentication with login and signup functionality through JWT.

## 🚀 Live Demo

[**View Imagify Live Demo**](https://imagify-shozab.vercel.app/)

## 📌 Project Overview

Imagify makes AI-powered image creation simple and accessible. Users can enter text descriptions and generate images using artificial intelligence through the Clipdrop API.

The platform combines AI image generation, user authentication, and a clean interface to provide a smooth image-generation experience.

## ✨ Key Features

- **AI Image Generation:** Generate images from text prompts using the Clipdrop API.
- **User Authentication:** Secure login and signup functionality.
- **JWT Authentication:** Token-based authentication.
- **Modern UI:** Clean and user-friendly interface.
- **SaaS Application:** Web-based platform for AI-powered image creation.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| MongoDB | Database |
| Express.js | Backend framework |
| React.js | Frontend development |
| Node.js | Backend runtime |
| Clipdrop API | AI image generation |
| JWT | Authentication |
| JavaScript | Application functionality |
| CSS | UI styling |
| Git & GitHub | Version control |
| Vercel | Deployment |

## 📂 Project Structure

```text
Imagify/
│
├── client/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── server/
│   ├── configs/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── ...
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shozabali06/Imagify.git
```

### 2. Navigate to the Project Directory

```bash
cd Imagify
```

### 3. Server Setup

Navigate to the server folder:

```bash
cd server
```

Install dependencies:

```bash
npm install
```

### 4. Configure Server Environment Variables

Create a `.env` file inside the `server` folder:

```env
MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
CLIPDROP_API=<your-clipdrop-api-key>
```

Replace the placeholder values with your actual credentials. Keep your API keys and secrets private.

### 5. Start the Backend Server

```bash
npm run server
```

### 6. Client Setup

Open another terminal and navigate to the client folder:

```bash
cd Imagify/client
```

Install dependencies:

```bash
npm install
```

### 7. Configure Client Environment Variables

Create a `.env` file inside the `client` folder:

```env
VITE_BACKEND_URL=<your-backend-server-url>
```

### 8. Start the Frontend

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

## 📋 Commands Summary

### Server Commands

| Command | Description |
|---|---|
| `npm install` | Install server dependencies |
| `npm run server` | Start the backend server |

### Client Commands

| Command | Description |
|---|---|
| `npm install` | Install client dependencies |
| `npm run dev` | Start the frontend development server |

## 🔑 Environment Variables

### Server (`server/.env`)

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB database connection string |
| `JWT_SECRET` | Secret key used for JWT authentication |
| `CLIPDROP_API` | API key for the Clipdrop image generation service |

### Client (`client/.env`)

| Variable | Description |
|---|---|
| `VITE_BACKEND_URL` | Backend server URL used by the frontend |

## 🎯 Project Objectives

- Make AI-powered image generation accessible through a web application.
- Convert text prompts into generated images.
- Implement user authentication and account access.
- Integrate a third-party AI image generation API.
- Build a full-stack SaaS application using the MERN stack.

## 🔮 Future Enhancements

- Image generation history.
- Download and save generated images.
- User dashboard and profile management.
- Additional image customization options.
- Improved image generation experience.

## 👩‍💻 Developer

**Bani Singh**

Computer Science and Engineering  
National Institute of Technology (NIT) Manipur

- GitHub: [Bani-singh](https://github.com/Bani-singh)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/bani-singh-831421366/)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>

<p align="center">
  <b>Built with ❤️ using the MERN Stack</b>
</p>
