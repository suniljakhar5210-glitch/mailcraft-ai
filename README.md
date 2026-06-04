# 🚀 MailCraft AI

MailCraft AI is an AI-powered email generation platform that helps users create professional, personalized, and well-structured emails in seconds. The application leverages Google's Gemini AI model to generate high-quality email content based on user requirements.

## ✨ Features

- 🔐 Secure User Authentication (Signup/Login/Logout)
- 🤖 AI-Powered Email Generation using Google Gemini
- 💾 Save Generated Emails to MongoDB
- 📱 Fully Responsive UI with Tailwind CSS
- ⚡ Fast API Routes with Next.js
- 🧠 Dynamic Prompt Engineering for Better Email Quality
- 🔒 JWT-Based Authentication & Authorization

---

## 🛠️ Tech Stack

### Frontend
- Next.js 15
- React
- Tailwind CSS

### Backend
- Next.js API Routes
- Node.js

### Database
- MongoDB Atlas
- Mongoose

### AI Integration
- Google Gemini API
- LangChain

### Authentication
- JWT (JSON Web Tokens)
- Cookies

---

## 📂 Project Structure

```bash
src/
│
├── app/
│   ├── api/
│   │   ├── users/
│   │   └── generate-email/
│   │
│   ├── login/
│   ├── signup/
│   └── generateEmail/
│
├── components/
│
├── dbConfig/
│
├── models/
│
└── middleware.js
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/suniljakhar5210-glitch/mailcraft-ai.git

cd mailcraft-ai
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env.local` file in the root directory:

```env
MONGO_URI=your_mongodb_connection_string

TOKEN_SECRET=your_secret_key

GOOGLE_API_KEY=your_gemini_api_key
```

### Run Development Server

```bash
npm run dev
```

Visit:

```text
http://localhost:3000
```

---

## 📸 Application Flow

```text
User Login
      ↓
Enter Email Details
      ↓
Gemini AI Generates Email
      ↓
Email Stored in MongoDB
      ↓
Display Generated Email
```

---

## 🎯 Future Improvements

- Email History Dashboard
- Multiple Email Tone Selection
- Copy to Clipboard
- Download as PDF
- Cover Letter Generator
- LinkedIn Message Generator
- Dark Mode Support

---

## 📚 What I Learned

Through this project, I gained hands-on experience with:

- Next.js App Router
- API Route Development
- MongoDB Atlas Integration
- JWT Authentication
- LangChain Framework
- Google Gemini API
- Full Stack Application Development
- Environment Variable Management
- AI Application Integration

---

## 👨‍💻 Author

Sunil Jakhar

GitHub:
https://github.com/suniljakhar5210-glitch

---

## ⭐ Support

If you found this project useful, consider giving it a star.