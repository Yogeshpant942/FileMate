# FileMate

**File Management Platform** — A modern, full-stack file management and processing platform built for seamless user experience. Manage, edit, and convert your files efficiently with powerful tools like PDF merging, image handling, background job processing, and cloud storage integration.

🔗 **Live Demo:** [filemate-1.onrender.com](https://filemate-1.onrender.com/)

## ✨ Features

- **Advanced File Management**: Upload, organize, and manage files securely.
- **File Processing**: PDF manipulation (merge, edit), image processing, and format conversions using `pdf-lib`, `pdf-merger-js`, `pptxgenjs`, and `fabric.js`.
- **Cloud Storage Integration**: Seamless integration with AWS S3 and Cloudinary for media and document storage.
- **Authentication**: Secure Login / Sign-up with Email, Google OAuth, and Facebook OAuth using Passport.js and JWT.
- **Background Jobs**: Asynchronous task processing with Redis and BullMQ (`server/src/worker.js`) for heavy file operations.
- **Responsive UI**: Modern interface powered by React 19, Vite, Ant Design, and TailwindCSS.
- **Security**: Rate limiting (`express-rate-limit` + `rate-limit-redis`), Helmet, input validation (`express-validator`), and sanitized filenames.

## 🛠️ Technologies Used

### Frontend (`client/`)
- **React 19** with **Vite 7**
- **Ant Design** & **TailwindCSS** for UI and styling
- **Redux Toolkit** for state management
- **React Dropzone** for drag-and-drop file uploads
- **Fabric.js**, **PDF.js**, & **pdf-lib** for browser-based file editing & rendering

### Backend (`server/`)
- **Node.js** & **Express 5**
- **MongoDB** & **Mongoose** for data storage
- **Redis** & **BullMQ** for background job queues
- **AWS S3 SDK** & **Cloudinary** for scalable cloud storage
- **Passport.js** for OAuth & JWT authentication
- **Nodemailer** & **Mailgen** for email notifications

## 📁 Project Structure

```text
FileMate/
├── client/                  # React + Vite frontend
│   ├── src/
│   │   ├── apps/
│   │   ├── auth/
│   │   ├── components/
│   │   ├── config/
│   │   ├── forms/
│   │   ├── hooks/
│   │   ├── layout/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── request/
│   │   ├── router/
│   │   ├── services/
│   │   ├── style/
│   │   ├── utils/
│   │   └── workers/
│   └── package.json
├── server/                  # Express API & BullMQ worker
│   ├── src/
│   │   ├── controllers/
│   │   ├── db/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── queues/
│   │   ├── routes/
│   │   ├── utils/
│   │   ├── validators/
│   │   ├── workers/
│   │   ├── app.js
│   │   ├── server.js
│   │   └── worker.js
│   └── package.json
├── docs/                    # Project documentation
├── docker-compose.yml       # Docker services (client, api, worker)
└── README.md
```

## 🚀 Installation & Setup

Ensure you have **Node.js**, **MongoDB**, and **Redis** installed and running on your system.

### 1. Clone the repository
```bash
git clone https://github.com/Yogeshpant942/FileMate.git
cd FileMate
```

### 2. Backend Setup
Navigate into the `server` directory and install dependencies:
```bash
cd server
npm install
```
Create a `.env` file in the `server` directory with your keys for MongoDB, Redis, AWS S3, Cloudinary, JWT secrets, and OAuth Client IDs (Google/Facebook).

Start the backend API server:
```bash
npm run dev:server
```
Start the background worker (in a separate terminal):
```bash
npm run dev:worker
```
*(Or run both in production with `npm run start:all`.)*

### 3. Frontend Setup
Open a new terminal, navigate to the `client` directory, and install dependencies:
```bash
cd client
npm install
```
Start the React development server:
```bash
npm run dev
```

## 🐳 Docker Support (Optional)
A `docker-compose.yml` and `docker-compose.override.yml` are included to build and run the `client` (port `5173`), `api` (port `8080`), and `worker` services:
```bash
docker compose up --build
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 📜 License
This project is open-source and available under the [MIT License](LICENSE).
