# 🤖 AlgoBuddy – Frontend (DSA Chatbot UI)

This is the **frontend interface** for AlgoBuddy, a domain-specific chatbot focused on **Data Structures and Algorithms (DSA)**.

It provides a clean, interactive chat UI where users can ask DSA-related questions and receive responses from a backend API.

---

## 🚀 Features

* 💬 Interactive chat interface
* 🎨 Modern dark theme UI
* ⚡ Fast and lightweight (pure HTML, CSS, JS)
* ⌨️ Enter key support
* 🤖 Typing indicator ("Typing...")
* 📌 Quick question buttons (Binary Search, Stack, DP)
* 📜 Scrollable chat history

---

## 📁 Project Structure

```
frontend/
│── index.html    # Main UI file
```

---

## 🛠️ Tech Stack

* HTML5
* CSS3
* JavaScript (Vanilla JS)

---

## ⚙️ How to Run

### 1️⃣ Open the Project

Simply open the file in your browser:

```
index.html
```

---

### 2️⃣ Connect Backend

Make sure your backend API is running at:

```
/api/chat
```

If running locally, update fetch URL if needed:

```js
fetch("http://localhost:3000/chat")
```

---

## 💡 Example Questions

* Explain Binary Search
* What is Stack?
* Explain Dynamic Programming
* Difference between Queue and Stack

---

## 🔌 API Integration

The frontend sends a POST request:

```json
{
  "message": "Your question"
}
```

Expected response:

```json
{
  "reply": "Bot response"
}
```

---

## 🎯 Future Improvements

* ✨ Chat animations (typing effect like ChatGPT)
* 🎙️ Voice input support
* 📱 Mobile UI improvements
* 🧠 Chat history storage (localStorage)
* 🎨 Advanced UI (glassmorphism / gradients)

---

## 👩‍💻 Author

Sakshi Mishra
B.Tech AIML 🚀

---

## ⭐ Support

If you like this project, give it a ⭐ and share it!
