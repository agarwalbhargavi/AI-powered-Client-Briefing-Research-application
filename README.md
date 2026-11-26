<div align="center">

<img src="assets/hero.svg" alt="Full-Stack GenAI" width="100%"/>

<br/>

### 🌈 Build an AI-powered web app, from click to completion

**[✨ Features](#-features)** &nbsp;•&nbsp; **[🎬 How it flows](#-how-it-flows)** &nbsp;•&nbsp; **[🚀 Launch it](#-launch-it)** &nbsp;•&nbsp; **[🗺️ Roadmap](#️-roadmap)** &nbsp;•&nbsp; **[💜 Credits](#-credits)**

<img src="assets/divider.svg" width="100%" alt=""/>

</div>

## 🎯 The Idea

Most GenAI demos live and die in a notebook. This one is a **complete, running stack**: a lively React UI, a fast Python API, a real Postgres database, and a real LLM, all wired together cleanly enough to grow into a product.

> 💡 **Swap the prompt. Change the model. Add your own feature.** The plumbing is already done.

<img src="assets/divider.svg" width="100%" alt=""/>

## ✨ Features

<table>
<tr>
<td width="33%" align="center" valign="top">

### 🩵
**Reactive Frontend**

Component-based **React** UI with a clean services layer for API calls.

</td>
<td width="33%" align="center" valign="top">

### 💚
**Blazing Backend**

**FastAPI**: async, typed, with free interactive docs.

</td>
<td width="33%" align="center" valign="top">

### 💗
**GenAI Brain**

LLM workflows plugged straight into backend logic.

</td>
</tr>
<tr>
<td width="33%" align="center" valign="top">

### 💛
**Managed Postgres**

**Supabase** gives production-grade PostgreSQL with zero server upkeep.

</td>
<td width="33%" align="center" valign="top">

### 🧡
**Clean REST APIs**

One simple, universal contract between every layer.

</td>
<td width="33%" align="center" valign="top">

### 💜
**Modular Design**

Swap any layer without breaking the rest.

</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎬 How It Flows

<div align="center">
<img src="assets/flow.svg" alt="Animated architecture: User to React to FastAPI to Supabase and LLM" width="100%"/>
</div>

<br/>

| Step | What happens |
|:----:|:-------------|
| 🩷 **1** | User interacts with the React frontend |
| 🩵 **2** | Frontend sends HTTP requests to FastAPI |
| 💚 **3** | FastAPI runs the application logic |
| 💛 **4** | Supabase handles database operations |
| 🧡 **5** | The configured LLM processes AI requests |
| 💜 **6** | Backend returns a structured response |
| 🌟 **7** | React renders the result |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧰 Tech Stack

| | Layer | Technologies |
|:-:|:------|:-------------|
| 🩵 | **Frontend** | React.js, JavaScript |
| 💚 | **Backend** | Python, FastAPI |
| 💛 | **Database** | Supabase (PostgreSQL) |
| 🧡 | **AI** | Generative AI / LLM integration |
| 💗 | **API** | REST |
| 🤍 | **Version Control** | Git, GitHub |

<img src="assets/divider.svg" width="100%" alt=""/>

## 📂 Project Structure

```text
fullstack-genai/
├── 🎨 frontend/
│   ├── src/
│   │   ├── components/    # reusable UI blocks
│   │   ├── pages/         # route-level views
│   │   ├── services/      # calls to the backend
│   │   └── App.jsx        # entry point
│   ├── package.json
│   └── .env
├── ⚙️ backend/
│   ├── main.py            # app + routes
│   ├── requirements.txt
│   └── .env
├── 🖼️ assets/             # animated SVGs used in this README
├── README.md
└── .gitignore
```

> 📝 Suggested structure. Adjust to match your repo.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 Launch It

> **You'll need:** Python 3.9+ · Node 18+ · a [Supabase](https://supabase.com) project · an LLM API key

### 1️⃣ Clone

```bash
git clone <YOUR_REPOSITORY_URL>
cd fullstack-genai
```

### 2️⃣ Start the backend 🐍

```bash
cd backend
python -m venv venv
```

<details>
<summary>🪟 Activate on Windows</summary>

```bash
venv\Scripts\activate
```
</details>

<details>
<summary>🍎🐧 Activate on macOS / Linux</summary>

```bash
source venv/bin/activate
```
</details>

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

| 🔗 | URL |
|:--|:----|
| **API** | http://localhost:8000 |
| **Interactive docs** | http://localhost:8000/docs |

### 3️⃣ Start the frontend ⚛️

In a **new terminal**:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL it prints. 🎉

### 4️⃣ Add your secrets 🔐

Create `backend/.env`:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
LLM_API_KEY=your_llm_api_key
```

> ⚠️ **Never commit `.env`.** Keep API keys and secrets out of version control.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧠 What This Project Explores

<div align="center">

| 🌐 Full-stack development | 🚀 FastAPI REST APIs | ⚛️ React architecture |
|:---:|:---:|:---:|
| **🐘 PostgreSQL integration** | **🤖 GenAI app development** | **🔌 Frontend ↔ Backend flow** |
| **🔐 Environment config** | **🧩 Modular design** | **📈 Scalable structure** |

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🗺️ Roadmap

- [ ] 🔑 User authentication and authorization
- [ ] 🧠 Advanced AI-powered workflows
- [ ] 💬 Conversation history and persistent storage
- [ ] 📄 File upload and document processing
- [ ] 🛡️ Improved error handling and logging
- [ ] 🧪 Automated testing and CI/CD
- [ ] ☁️ Cloud deployment

<img src="assets/divider.svg" width="100%" alt=""/>

## 💜 Credits

Based on the tutorial **[Build a Full-Stack GenAI Project in 4 Hours (FastAPI, React, Supabase)](https://youtu.be/qF5il_9IwME)** by **Dave Ebbelaar**. Thank you for the clear, practical walkthrough!

## 📄 License

Intended for **educational and learning purposes**. See the original tutorial and any associated repository for licensing terms.

<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

### 👩‍💻 Built by Bhargavi

[GitHub](https://github.com/agarwalbhargavi) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/bhargavi-agarwal-345675270) &nbsp;·&nbsp; [Portfolio](https://bhargavi-portfolio-one.vercel.app)

⭐ **Star the repo if it helped you!** ⭐

</div>
