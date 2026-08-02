 # 🧠 AI Wellness Assistant

An AI-powered mental health and wellness platform built using React, Flask, MongoDB, and Hugging Face Transformers. The application helps users improve their well-being through an AI companion, mood tracking, habit tracking, self-assessment, breathing exercises, and personalized wellness insights.

---

## 🚀 Features

- 🤖 AI Companion
- 😊 Mood Tracker
- 📊 Mood Dashboard
- ✅ Habit Tracker
- 📝 To-Do List
- 🧘 Breathing Exercises
- 📋 Wellness Self Assessment
- 👤 User Authentication
---

## 🛠️ Tech Stack

### Frontend
- **Framework**: React.js (v18+)
- **Build Tool**: Vite
- **Styling**: Vanilla CSS (Glassmorphism design system)
- **Icons**: Lucide React
- **Routing**: React Router DOM

### Backend
## 🛠️ Tech Stack

### Backend
- **Framework:** Flask
- **Database:** MongoDB Community Server (Local)
- **Authentication:** JWT & Bcrypt
- **AI/ML:** Hugging Face Transformers & PyTorch

---

## 📐 System Architecture

```mermaid
graph LR
    User((User)) -- interacts with --> Frontend[React + Vite]
    Frontend -- API Requests --> Backend[Flask API]
    Backend -- Auth/Data --> DB[(MongoDB)]
    Backend -- Analysis --> AI[Transformers/PyTorch]
```

---

## ⚙️ Setup Instructions

### Prerequisites
1.  Navigate to the backend directory:
   ```cmd
  cd backend
   ```
2. Create and activate a virtual environment:
   ```cmd
   python -m venv venv
   venv\Scripts\activate
   ```
3. Install dependencies:
   ```cmd
   pip install -r requirements.txt
   ```
4. Configure `.env`:
   ```env
   SECRET_KEY=yoursecretkey
   MONGO_URI=mongodb://localhost:27017/mental_health_db
   JWT_SECRET=yourjwtsecret
   ```
5. Run the server:
   ```cmd
   python app.py
   ```
   *The API will be available at `http://localhost:5000`*

### 2. Frontend Setup
1. Navigate to the frontend directory:
   ```cmd
   cd frontend
   ```
2. Install dependencies:
   ```cmd
   npm install
   ```
3. Run the development server:
   ```cmd
   npm run dev
   ```
   *The UI will be available at `http://localhost:5173`*

---

## 🔒 Environment Variables

Ensure you have a `.env` file in the `backend/` folder with the following:
```env
SECRET_KEY=your_secret_key
MONGO_URI=mongodb://localhost:27017/mental_health_db
JWT_SECRET=your_jwt_secret
```

---

## 🤝 Contributing
Feel free to fork this project and submit pull requests for any features or improvements!
