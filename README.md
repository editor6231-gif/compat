# BiteWise — Food Discovery & Price Comparison Platform

**Core Promise:** *Search once. Compare everything available. Find the best deal. Order comfortably.*

BiteWise is a full-stack food delivery price comparison web application and installable Progressive Web App (PWA) built with **Python**, **FastAPI**, **SQLAlchemy**, **Jinja2**, **HTML5/CSS3**, and **Vanilla JavaScript**.

---

## Key Features
- **Universal Food & Restaurant Search:** Live suggestions, dietary filters (`Veg` / `Non-Veg` / `Egg`), category filters, city selection, and sorting by **actual all-in payable price** or rupee savings.
- **Strict Variant Matching:** Compares only identical dish sizes and quantities (e.g., *Regular 500g* vs *Family Bucket 1.1kg*) so totals are never misleading.
- **Smart Price Comparison Engine:** Computes transparent checkout estimates (`Item Price - Discounts - Coupon + Delivery + Packaging + Platform Fee + Taxes`), enforces minimum order thresholds, validates coupon caps, and never treats missing/undisclosed fees as `₹0`.
- **Modular Platform Architecture:** Independent adapters (`SwiggyProvider`, `ZomatoProvider`, `ONDCProvider`, `DemoProvider`). Without official partner API keys, live integrations report `unavailable` honestly and fall back to clearly-labeled **Simulated Demo** data.
- **Order Handoff Confirmation:** Transparent modal displaying official platform links and disclaimers (does not fake automated ordering or cart transfers).
- **Personal Dashboard & Smart Features:**
  - Price Drop Alerts + In-App Notifications
  - Smart Deal Finder & Budget Meals (`Under ₹150 / ₹250 / ₹400`)
  - Similar Food Finder & Coupon Manager
  - Group Food Comparison (shared delivery fee & threshold coupons)
  - Savings Tracker (Chart.js)
  - AI Food Assistant (optional LLM API key or deterministic rule-based DB advisor)
- **Protected Admin Console:** Backend role-checked `/admin` dashboard for managing demo prices (auto-evaluating user alerts), platforms, restaurants, coupons, users, and audit logs.
- **Android-Installable PWA:** Web app manifest, app icons, Service Worker offline shell (`/offline`), and mobile bottom navigation.

---

## Setup Instructions (Beginner-Friendly)

### 1. Prerequisites
- **Python 3.11+** installed on your computer.
- Open the project folder (`comparator`) in VS Code or Terminal.

### 2. Create Virtual Environment & Install Dependencies
On **Windows PowerShell**:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Configure Environment Variables (Optional for Local Demo)
Copy `.env.example` to `.env`:
```powershell
Copy-Item .env.example .env
```
- **Required for local demo:** Nothing extra! BiteWise uses SQLite (`data/bitewise.db`) automatically.
- **Optional credentials in `.env`:**
  - `DATABASE_URL`: Set this to your Supabase/PostgreSQL connection string when deploying online.
  - `SWIGGY_API_KEY`, `ZOMATO_API_KEY`, `ONDC_BAP_ID`: Official partner API credentials when approved.
  - `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`: Optional Google Sign-In.
  - `AI_PROVIDER` / `AI_API_KEY`: Optional LLM provider for the Food Assistant (works without it in Rule-Based Mode).

### 4. Initialize & Seed Database
```powershell
.\.venv\Scripts\python.exe -m scripts.seed_db
```

### 5. Run the Application
```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```
Open **http://localhost:8000** in your browser.

### 6. Demo Accounts (For Testing)
- **Standard User:** `demo@bitewise.local` / `DemoUser@2026`
- **Admin User:** `admin@bitewise.local` / `Admin@BiteWise2026`

---

## Running Automated Tests
```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

---

## Installing as an Android App (PWA)
1. Host BiteWise over HTTPS (e.g., Render, Railway, or Fly.io) or connect over local network.
2. Open the site in **Google Chrome on Android**.
3. Tap the **Install** banner (or Chrome menu `⋮` &rarr; **Add to Home screen / Install app**).
*(Note: BiteWise is a Progressive Web App, not a native `.apk` package.)*

---

## Project Documentation
- [Product Requirements (PRD)](docs/PRD.md)
- [Architecture Overview](docs/ARCHITECTURE.md)
- [Database Schema](docs/DATABASE_SCHEMA.md)
- [Platform API Integration Guide](docs/API_INTEGRATION.md)
- [Development Roadmap](docs/DEVELOPMENT_ROADMAP.md)
