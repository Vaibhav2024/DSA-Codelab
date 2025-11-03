# 🧠 DSA Codelab – Interactive Learning Platform

DSA Codelab is an **interactive full-stack learning platform** designed to help students **learn, visualize, and practice Data Structures and Algorithms (DSA)** in a hands-on environment.  
It provides **real-time code compilation**, **interactive algorithm visualizations**, and a **secure contest mode** for conducting coding challenges.

---

## 🚀 Features

- 💻 **Real-Time Code Editor:** Compile and execute DSA problems directly in the browser.  
- 🧩 **Algorithm Visualizations:** Understand sorting, searching, and graph algorithms through visual animations.  
- 🧠 **Secure Contest Mode:** Fullscreen enforcement, tab-switch detection, and copy-prevention ensure fair participation.  
- ⚙️ **Asynchronous Processing:** Integrated **RabbitMQ** for managing code execution tasks efficiently.  
- 🧱 **Scalable Architecture:** Decoupled frontend, backend, and messaging layers for high performance.  

---

## 🧰 Tech Stack

| Layer | Technologies |
|-------|---------------|
| **Frontend** | React.js, HTML5, CSS3, JavaScript |
| **Backend** | Node.js, Express.js |
| **Messaging Queue** | RabbitMQ |
| **Database** | MongoDB |
| **Version Control** | Git, GitHub |
| **Tools** | Postman, VS Code |

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally 👇

```bash
# Clone the repository
git clone https://github.com/<your-username>/DSA-Codelab.git
cd DSA-Codelab

# Install dependencies
npm install

# Start the backend server
cd backend
npm start

# Run the frontend
cd ../frontend
npm start
