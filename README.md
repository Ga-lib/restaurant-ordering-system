# Smart Restaurant Ordering System

**Live demo:** https://restaurant-ordering-system-sand.vercel.app

A full-stack restaurant platform that runs the whole flow of a restaurant in one system: customers browse the menu and order, the kitchen works a live queue, waiters manage tables, riders handle deliveries, and the owner sees the business through dashboards and AI-written reports. Prices are in Bangladeshi Taka (৳).

## Features by role

| Role | What they can do |
|---|---|
| **Customer** | Browse the menu, add to cart, order (dine-in, takeaway or delivery), track order status live, see past orders, leave reviews |
| **Admin / Owner** | Dashboard overview with charts, manage menu, tables, users, promotions and system settings, view orders, print bill slips, generate an **AI business report** |
| **Kitchen** | Live order queue, update each order as it is prepared |
| **Waiter** | Table status and dine-in orders |
| **Rider** | Delivery dashboard for assigned orders |

### Smart features

- **AI business reports:** the backend gathers sales and order data and asks Google Gemini to write an owner-friendly report
- **Weather-aware suggestions:** current weather from Open-Meteo is turned into tags (sunny, rainy, cloudy) to drive menu promotions
- **Role-based access:** protected routes on the frontend and token-checked API endpoints for each role
- **3D and motion UI:** an interactive 3D burger (Three.js), video hero sections, page transitions, light/dark theme

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router 7, Framer Motion, Three.js (React Three Fiber), Recharts, Google Maps |
| Backend | Django 6, Django REST Framework, Gunicorn |
| Data & auth | Firebase (Firestore, Authentication, Storage) |
| Media | Cloudinary |
| AI & data APIs | Google Gemini, Open-Meteo |
| Hosting | Vercel (frontend) |

## Architecture

```
React SPA (Vercel)  ──REST/JSON──▶  Django REST API  ──▶  Firebase Firestore / Auth
      │                                   │
      └── Firebase Auth (login)           ├──▶ Gemini (AI reports)
                                          ├──▶ Open-Meteo (weather tags)
                                          └──▶ Cloudinary (images)
```

The backend is split into Django apps, one per domain: `menu`, `orders`, `tables`, `users`, `reviews`, `promotions`, `payments`, `inventory`, `notifications`, `ai_reports` and `settings`. Each exposes its endpoints under `/api/<app>/`.

## Run locally

**Backend**

```bash
cd backend
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
# add your Firebase service-account key and a .env with GEMINI_API_KEY and Cloudinary keys
python manage.py runserver
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

## Project structure

```
backend/    Django project: config/, apps/ (one per domain), firebase/, utils/
frontend/   React app: pages/ per role (customer, admin, kitchen, waiter, rider, auth), components/
docs/       Product plan and design decisions
```

## License

MIT
