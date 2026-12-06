# AGENTS.md — BiteWise Project Conventions & Engineering Rules

## 1. Product Identity & Core Honesty Rules
- **Product Name:** BiteWise ("Search once. Compare everything available. Find the best deal. Order comfortably.")
- **Strict Honesty:**
  - Never scrape third-party platforms or bypass anti-bot protections.
  - Never invent official partner API endpoints, checkout URLs, or live prices.
  - Always label simulated prices clearly as **Simulated Demo** when partner credentials are absent.
  - Never coerce missing/unknown fee values (`None`) to `0`. Display "Not disclosed" and downgrade price confidence to `partial`.
  - Never claim clicking "Order Now" places an order automatically or transfers a third-party cart.

## 2. Technology Stack
- **Backend:** Python, FastAPI, SQLAlchemy 2.0, Pydantic v2.
- **Frontend:** Server-rendered Jinja2 templates, HTML5, CSS3 (design tokens in `app/static/css/tokens.css`), Vanilla JS (ES modules). No React/Next.js.
- **Database:** SQLite locally (`data/bitewise.db`), PostgreSQL/Supabase-compatible via `DATABASE_URL`.
- **Testing:** Pytest + FastAPI `TestClient` + live browser checks.

## 3. Coding & Architecture Standards
- Keep business logic inside `app/services/` and `app/providers/`, never inside route handlers or Jinja2 templates.
- Exact variant matching: Price comparisons MUST match on exact `food_variant_id` (same restaurant, dish, quantity/size, and customizations). Never compare mismatched sizes as identical.
- Exact total formula:
  `final_total = item_price - item_discount - coupon_discount - membership_discount + delivery_fee + packaging_fee + platform_fee + tax_amount`
  (only when all required components are present; missing fees must be flagged).
- All state-changing web routes must verify CSRF tokens; all `/admin` routes must enforce `require_admin` on the backend.
- Passwords are hashed using salted `hashlib.scrypt` (`hmac.compare_digest` verification) and never logged or serialized.
- Never expose raw stack traces or `.env` secrets to users.

## 4. Verification Checklist Before Reporting Done
- Run `pytest` and ensure 100% pass rate.
- Boot the server and verify key pages, APIs, mobile responsiveness, zero broken links/images, and zero console errors.
