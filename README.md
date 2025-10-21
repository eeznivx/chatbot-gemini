# 🤖 Gemini AI Chatbot

A simple web-based chatbot powered by **Google Gemini 1.5 Flash**, built using **Node.js**, **Express**, and a clean HTML/CSS/JS frontend.

---

## 🌟 Features
✅ Accepts user text input in the browser
✅ Sends message to a Node.js backend using `fetch()`
✅ Calls Gemini AI to generate a smart, dynamic reply
✅ Displays AI responses in real-time

---

## 🧠 Key Takeaways
- A chatbot simulates natural conversation between user and machine.
- Gemini AI enables smart, dynamic responses through its API.
- The `fetch()` function links the browser frontend to the backend asynchronously.
- Express routes handle incoming user messages and send them to Gemini AI.
- This project unifies the UI, backend logic, and AI processing into one seamless workflow.

---

## ⚙️ Setup & Run

### 1️⃣ Install dependencies
```bash
npm install
```

### 2️⃣ Add your Gemini API key
Create a `.env` file:
```bash
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
```

### 3️⃣ Start the server
```bash
npm start
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📂 Folder Structure
```
gemini-chatbot/
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── server.js
├── package.json
└── .env
```

---

## 🧾 License
MIT License © 2025 VINZEE
