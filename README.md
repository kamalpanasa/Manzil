# Manzil – AI Travel Planner 🌍✈️

Manzil is a next-generation AI Travel Planner designed to eliminate the friction of travel preparation. By leveraging the power of Groq AI (Llama 3.1), Manzil consolidates itinerary generation, budget allocation, interactive routing, live weather forecasting, and expense tracking into one seamless and highly personalized experience.

## ✨ Features
* **🤖 Smart AI Itineraries:** Generate highly personalized day-by-day travel plans using Groq (Llama 3.1) based on your budget, dates, and interests.
* **🗺️ Interactive Route Mapping:** Visualize your daily routes with dynamic waypoints using Leaflet and the OSRM Navigation API.
* **💰 Budget & Expense Tracking:** Log expenses in real-time, view multi-currency conversions, and get visual warnings when you are nearing your budget limits.
* **⛅ Live 7-Day Weather:** Integrated with Open-Meteo to provide accurate forecasts for your destination.
* **🔐 Secure Authentication:** Full user registration, login, and session management powered by Supabase Auth (with Row Level Security).
* **📄 Offline Export:** Export your generated itineraries to a beautiful Vector PDF for offline usage while traveling.

## 🛠️ Tech Stack
* **Frontend:** React, Vite, React-Router, Lucide-React, Leaflet, Recharts.
* **Backend:** Python, FastAPI.
* **Database & Auth:** Supabase (PostgreSQL).
* **AI Engine:** Groq API (Llama 3.1 8B Instant).
* **External APIs:** Open-Meteo (Weather), OSRM (Routing).
* **Deployment:** Vercel (Frontend), Hugging Face Spaces (Backend).

## 🚀 Getting Started Locally

### Prerequisites
* Node.js (v18+)
* Python 3.10+
* Supabase Account
* Groq API Key

### 1. Clone the repository
```bash
git clone https://github.com/kamalpanasa/Manzil.git
cd Manzil
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```
Create a `.env` file in the `backend` folder:
```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.1-8b-instant
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_service_role_key
FRONTEND_ORIGIN=http://localhost:5000
```
Start the backend server:
```bash
uvicorn app.main:app --reload --port 8000
```

### 3. Frontend Setup
```bash
cd frontend
npm install
```
Create a `.env` file in the `frontend` folder:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_BASE_URL=http://localhost:8000
```
Start the frontend development server:
```bash
npm run dev
```

## 📝 License
This project is licensed under the MIT License.
