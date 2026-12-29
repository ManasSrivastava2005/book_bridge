# 📚 Book Bridge

### Discover books. Build better reading habits. Learn together.

**Book Bridge** is a full stack digital library platform that brings book discovery, borrowing, study tools, and academic collaboration together in one place.

<p align="center">
  <a href="https://github.com/ManasSrivastava2005/book_bridge">View repository</a>
  ·
  <a href="http://127.0.0.1:8000/docs">Explore the API</a>
</p>

---

## ✨ What you can do

| 📖 Find and read | 🎓 Study and create | 🤝 Connect and contribute |
|---|---|---|
| Explore book management and discovery features, track reading activity, and use reader tools. | Access digital resources, notes, question banks, quizzes, syllabus uploads, academic tasks, and exam modules. | Join study rooms, message members, share reviews, earn badges and XP, and take part in leaderboards. |

### Platform features

- **Accounts and profiles** — registration, login, and profile management.
- **Borrowing and reservations** — manage borrowing records and reserve books.
- **Reviews and notifications** — share book reviews and receive notifications.
- **Digital learning resources** — organize notes, resources, and question banks.
- **Reading activity** — record reading sessions and daily progress.
- **AI summaries** — summarize books with local model support.
- **QR scanning** — scan QR codes in the app.

> Feature availability can depend on a user’s role and the application configuration.

## 🧰 Built with

| Area | Technology |
|---|---|
| Frontend | React 18, Vite 6, TypeScript |
| Styling | Tailwind CSS 3, PostCSS |
| Backend | Python 3.14, FastAPI, Uvicorn |
| Database | PostgreSQL 18, SQLAlchemy |
| Authentication | JWT, bcrypt |
| Frontend routing and requests | React Router, Axios |
| Machine learning | PyTorch (CPU), Transformers |
| AI configuration | Google GenAI SDK, OpenAI SDK dependencies |
| Version control | Git, GitHub |

## 🚀 Get started

### Prerequisites

Install **Python 3.14**, **Node.js and npm**, **PostgreSQL**, and **Git**.

### 1. Clone the project

```bash
git clone https://github.com/ManasSrivastava2005/book_bridge.git
cd book_bridge
```

### 2. Set up the backend

Create and activate a virtual environment:

```bash
py -3.14 -m venv .venv
.venv\Scripts\activate
```

Install the backend packages:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If the QR-code package is not already installed, add it with:

```bash
python -m pip install "qrcode[pil]"
```

### 3. Configure PostgreSQL

Start PostgreSQL and create the project database:

```sql
CREATE DATABASE book_bridge;
```

Copy the example environment file and update the database connection in `.env`:

```cmd
copy .env.example .env
```

```env
DATABASE_URL=postgresql+psycopg2://postgres:YOUR_PASSWORD@localhost:5432/book_bridge
```

Replace `YOUR_PASSWORD` with your PostgreSQL password. Set any other values required by `.env.example`. Keep `.env` private and never commit real credentials or secret keys.

The application registers its SQLAlchemy models and creates missing tables when it starts.

### 4. Start the backend

From the project root, with the virtual environment active:

```bash
python -m uvicorn app.main:app --reload
```

The API is available at **http://127.0.0.1:8000**.

### 5. Start the frontend

In a second terminal:

```cmd
cd frontend
npm ci
npm run dev
```

The frontend is available at **http://localhost:5173**.

## 🔌 API and developer links

| Resource | Address |
|---|---|
| API homepage | [http://127.0.0.1:8000/](http://127.0.0.1:8000/) |
| Health check | [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health) |
| Interactive API docs | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) |
| OpenAPI schema | [http://127.0.0.1:8000/openapi.json](http://127.0.0.1:8000/openapi.json) |
| GitHub repository | [ManasSrivastava2005/book_bridge](https://github.com/ManasSrivastava2005/book_bridge) |

## ⚙️ Configuration

Book Bridge reads local settings from `.env`. Common variables include:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET_KEY` | JWT signing secret |
| `JWT_EXPIRY_MINUTES` | Token lifetime |
| `OPENAI_API_KEY` | Retained cloud API configuration |
| `GEMINI_API_KEY` | Retained cloud API configuration |
| `LOCAL_SUMMARY_MODEL_NAME` | Local summarization model name |
| `LOCAL_SUMMARY_THREADS` | Number of local summarization threads |
| `CORS_ORIGINS` | Allowed frontend origins |

See `.env.example` for the complete list.

## 🧠 Local book summaries

The configured local summarization model uses Hugging Face Transformers with CPU based PyTorch:

```env
LOCAL_SUMMARY_MODEL_NAME=google/flan-t5-base
LOCAL_SUMMARY_THREADS=4
```

The model may download the first time the summarization feature is used.

## 🛠️ Useful commands

Run these from the `frontend` directory:

```bash
npm run dev
npm run build
npm run preview
```

Run the backend from the project root:

```bash
python -m uvicorn app.main:app --reload
```

## 🗂️ Project layout

```text
book_bridge/
├── app/
│   ├── ml/
│   ├── models/
│   ├── routers/
│   ├── schemas/
│   ├── services/
│   ├── config.py
│   ├── database.py
│   ├── dependencies.py
│   └── main.py
├── frontend/
│   ├── public/
│   ├── scripts/
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
├── uploads/
├── requirements.txt
├── requirements-ml.txt
├── requirements-dev.txt
├── .env.example
└── README.md
```

## 🔐 Security reminders

- Keep `.env` private.
- Never commit API keys, passwords, or JWT secrets.
- Use strong, unique credentials.
- Configure CORS for your deployment environment.
- Review authentication and authorization before making the app public.

## 👨‍💻 Developer

**Manas Srivastava**  
B.Tech, Computer Science and Engineering · Cloud Computing & Automation  
[GitHub profile](https://github.com/ManasSrivastava2005)

---

*Built to make digital libraries smarter, learning more accessible, and academic collaboration easier.* 🚀
