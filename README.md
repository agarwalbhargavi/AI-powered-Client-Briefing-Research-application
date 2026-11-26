<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F5AF0,50:2CB67D,100:00C2FF&height=220&section=header&text=Full-Stack%20GenAI&fontSize=62&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Where%20React%20meets%20FastAPI%20meets%20Intelligence&descAlignY=58&descSize=20" alt="Full-Stack GenAI banner" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2CB67D&center=true&vCenter=true&width=640&lines=Ask+anything.+Get+AI-powered+answers.;React+%E2%9A%9B%EF%B8%8F+%2B+FastAPI+%E2%9A%A1+%2B+Supabase+%F0%9F%90%98;One+stack.+Infinite+possibilities.+%F0%9F%9A%80" alt="Typing animation" />
</a>

<br/>

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![OpenAI](https://img.shields.io/badge/LLM-Powered-7F5AF0?style=for-the-badge&logo=openai&logoColor=white)

![Status](https://img.shields.io/badge/status-in%20development-2CB67D?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-00C2FF?style=flat-square)
![License](https://img.shields.io/badge/license-educational-7F5AF0?style=flat-square)

**A modern, modular, AI-powered web platform, from click to completion.**

[✨ Features](#-features) · [🏗️ Architecture](#️-architecture) · [⚡ Quick Start](#-quick-start) · [🔮 Roadmap](#-roadmap) · [🙏 Credits](#-credits)

</div>

---

## 🌌 The Idea

Most GenAI demos stop at a notebook. This one doesn't.

This project shows how to wire a **real frontend**, a **real backend**, a **real database**, and a **real LLM** into one clean, scalable application: the kind you can actually grow into a product.

> 💡 **Think of it as a launchpad.** Swap the prompt, change the model, add your own features. The foundation is already built.

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🎨 Reactive Frontend
Fast, component-based UI built with **React** and a dedicated services layer for clean API calls.

### ⚡ Blazing Backend
**FastAPI** delivers async performance, automatic validation, and free interactive docs.

</td>
<td width="50%" valign="top">

### 🧠 GenAI Brain
LLM-powered workflows plugged straight into the backend, ready for chat, summarisation, or your own idea.

### 🐘 Managed Postgres
**Supabase** gives you a production-grade PostgreSQL database with zero server headaches.

</td>
</tr>
<tr>
<td colspan="2" align="center">

### 🧩 Modular by Design
Frontend, backend, and database each own their responsibility, so you can scale or swap any layer without breaking the rest.

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

| Layer | Technology | Why it's here |
|:------|:-----------|:--------------|
| 🎨 **Frontend** | React.js, JavaScript | Component-driven, snappy UI |
| ⚙️ **Backend** | Python, FastAPI | Async, typed, auto-documented |
| 🗄️ **Database** | Supabase (PostgreSQL) | Hosted, relational, developer-friendly |
| 🤖 **AI** | Generative AI / LLM | The intelligence layer |
| 🔌 **API** | REST | Simple, universal communication |
| 🌱 **Version Control** | Git, GitHub | Collaboration and history |

---

## 🏗️ Architecture

```mermaid
flowchart TD
    U([👤 User]) --> F[🎨 React Frontend]
    F -- HTTP / REST --> B[⚡ FastAPI Backend]
    B --> D[(🐘 Supabase<br/>PostgreSQL)]
    B --> L{{🧠 GenAI / LLM}}
    D --> R[📦 API Response]
    L --> R
    R --> F
    F --> U

    style U fill:#7F5AF0,color:#fff,stroke:none
    style F fill:#61DAFB,color:#000,stroke:none
    style B fill:#009688,color:#fff,stroke:none
    style D fill:#3ECF8E,color:#000,stroke:none
    style L fill:#FF8906,color:#000,stroke:none
    style R fill:#2CB67D,color:#fff,stroke:none
```

### 🔄 The Journey of a Request

```text
 1️⃣  User interacts with the React UI
 2️⃣  Frontend fires an HTTP request at FastAPI
 3️⃣  FastAPI runs the application logic
 4️⃣  Supabase handles data reads and writes
 5️⃣  The LLM processes any AI-powered request
 6️⃣  Backend returns a clean, structured response
 7️⃣  React renders the result ✨
```

---

## 📂 Project Structure

```text
fullstack-genai/
│
├── 🎨 frontend/
│   ├── src/
│   │   ├── components/     # Reusable UI building blocks
│   │   ├── pages/          # Route-level views
│   │   ├── services/       # API calls to the backend
│   │   └── App.jsx         # App entry point
│   ├── package.json
│   └── .env
│
├── ⚙️ backend/
│   ├── main.py             # FastAPI app and routes
│   ├── requirements.txt
│   └── .env
│
├── 📘 README.md
└── 🚫 .gitignore
```

> 📝 This is a suggested structure. Adjust it to match your repository.

---

## ⚡ Quick Start

> **Prerequisites:** Python 3.9+, Node.js 18+, a [Supabase](https://supabase.com) project, and an LLM API key.

### 1️⃣ Clone the repo

```bash
git clone <YOUR_REPOSITORY_URL>
cd fullstack-genai
```

### 2️⃣ Launch the backend 🐍

```bash
cd backend
python -m venv venv
```

<details>
<summary><b>🪟 Windows</b></summary>

```bash
venv\Scripts\activate
```
</details>

<details>
<summary><b>🍎 macOS / 🐧 Linux</b></summary>

```bash
source venv/bin/activate
```
</details>

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

| 🔗 Service | URL |
|:-----------|:----|
| Backend API | http://localhost:8000 |
| Interactive Docs (Swagger) | http://localhost:8000/docs |

### 3️⃣ Launch the frontend ⚛️

Open a **second terminal**:

```bash
cd frontend
npm install
npm run dev
```

Then open the local URL shown in your terminal. 🎉

### 4️⃣ Configure your secrets 🔐

Create a `.env` file in `backend/`:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
LLM_API_KEY=your_llm_api_key
```

> ⚠️ **Never commit your `.env` file.** Keep API keys and secrets out of version control.

---

## 🧠 What I Explored

<div align="center">

| | | |
|:---:|:---:|:---:|
| 🌐 **Full-stack development** | 🚀 **FastAPI REST APIs** | ⚛️ **React architecture** |
| 🐘 **PostgreSQL integration** | 🤖 **GenAI app development** | 🔌 **Frontend ↔ Backend flow** |
| 🔐 **Environment config** | 🧩 **Modular design** | 📈 **Scalable structure** |

</div>

---

## 🔮 Roadmap

- [ ] 🔑 User authentication and authorization
- [ ] 🧠 Advanced AI-powered workflows
- [ ] 💬 Conversation history and persistent storage
- [ ] 📄 File upload and document processing
- [ ] 🛡️ Improved error handling and logging
- [ ] 🧪 Automated testing and CI/CD
- [ ] ☁️ Cloud deployment

---

## 🤝 Contributing

Ideas and improvements are welcome!

1. 🍴 Fork the repo
2. 🌿 Create a branch: `git checkout -b feature/amazing-idea`
3. 💾 Commit your changes: `git commit -m "Add amazing idea"`
4. 📤 Push: `git push origin feature/amazing-idea`
5. 🎯 Open a Pull Request

---

## 🙏 Credits

This project is based on the tutorial:

> 🎥 **[Build a Full-Stack GenAI Project in 4 Hours (FastAPI, React, Supabase)](https://youtu.be/qF5il_9IwME)**
> by **Dave Ebbelaar**

Huge thanks for the clear, practical walkthrough. 💜

---

## 📄 License

This project is intended for **educational and learning purposes**. Refer to the original tutorial and any associated repository for applicable licensing terms.

---

<div align="center">

### 👩‍💻 Built by Bhargavi

[![GitHub](https://img.shields.io/badge/GitHub-agarwalbhargavi-181717?style=for-the-badge&logo=github)](https://github.com/agarwalbhargavi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bhargavi%20Agarwal-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/bhargavi-agarwal-345675270)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-7F5AF0?style=for-the-badge&logo=vercel&logoColor=white)](https://bhargavi-portfolio-one.vercel.app)

⭐ **If this helped you, drop a star. It keeps the project glowing!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C2FF,50:2CB67D,100:7F5AF0&height=120&section=footer" width="100%" alt="footer"/>

</div>
