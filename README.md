# MultiplierAI — Full Stack Assignment

| | Link |
|---|---|
| 🌐 **Frontend** | https://multiplerai-frontend-assignment.vercel.app |
| ⚙️ **Backend API** | https://multiplerai-backend-assignment.onrender.com |
| 📖 **API Docs** | https://multiplerai-backend-assignment.onrender.com/docs |
| 📦 **Repository** | https://github.com/UxHarshit/fullstack |

## Clone Instructions

This repository uses **Git submodules** for the backend and frontend. Use the command below to clone everything at once:

```bash
git clone --recurse-submodules https://github.com/UxHarshit/fullstack.git
cd fullstack
```

If you already cloned without `--recurse-submodules`, run:

```bash
git submodule update --init --recursive
```

---

## Local Setup

### Backend

```bash
cd backend
pip install -r requirements.txt
fill .env      # fill in MONGO_URI and SECRET_KEY
uvicorn main:app --reload
# Runs at http://localhost:8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# Runs at http://localhost:5173
```

> The frontend points to the live Render API by default. To switch to your local backend, update the `API` constant at the top of `src/App.jsx`:
> ```js
> const API = "http://localhost:8000";
> ```

---

## Environment Variables

Create a `.env` file inside the `backend/` folder:

```env
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/
DB_NAME=jwt_auth_db
SECRET_KEY=your-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```


---

## API Endpoints

