# VirtuHire — GCC Offshore Staffing Platform

Hire trained offshore staff in 48 hours. Pre-vetted Admin, Sales & Design talent managed through one clean dashboard.

## Project Structure

```
virtuhire/
├── backend/           # Django REST API
│   ├── accounts/      # User, ClientProfile, auth, OTP
│   ├── candidates/    # CandidateProfile, browse, apply
│   ├── hiring/        # HiringRequest, Shortlist, Interview, Employee
│   ├── billing/       # Invoice, Payment, Stripe
│   ├── contracts/     # Digital contract signing
│   ├── support/       # Ticket system
│   ├── notifications/ # In-app notifications
│   └── virtuhire/     # Django project settings
├── frontend/          # Next.js frontend
│   └── src/
│       ├── app/       # Pages (landing, client portal, dashboard, candidate)
│       ├── lib/       # API client
│       ├── context/   # Language (EN/AR), Auth, Notifications
│       └── components/# Navbar, Footer, sections, UI
```

## Tech Stack

- **Frontend:** Next.js 14, TypeScript, Tailwind CSS, Framer Motion
- **Backend:** Django 4.2+, Django REST Framework, SimpleJWT
- **Database:** PostgreSQL
- **Payments:** Stripe
- **Storage:** AWS S3 (for CVs, documents, voice intros)
- **Deployment:** Vercel (frontend) + Railway (backend)

---

## Local Setup

### 1. Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env
# Edit .env with your database credentials

# Create PostgreSQL database
createdb virtuhire

# Run migrations
python manage.py migrate

# Create superuser (for admin panel)
python manage.py createsuperuser

# Import seed candidates
python manage.py import_candidates candidates_data.csv

# Run server
python manage.py runserver
```

Backend will be at: `http://localhost:8000`
Admin panel: `http://localhost:8000/admin/`

### 2. Frontend

```bash
cd frontend

# Install dependencies
npm install

# Setup environment
cp .env.example .env.local
# Ensure NEXT_PUBLIC_API_URL=http://localhost:8000/api

# Run dev server
npm run dev
```

Frontend will be at: `http://localhost:3000`

---

## Deployment

### Backend → Railway

1. Push `backend/` to a GitHub repo
2. Connect repo to Railway
3. Add PostgreSQL plugin in Railway
4. Set environment variables:
   - `SECRET_KEY` (generate a secure key)
   - `DEBUG=False`
   - `DATABASE_URL` (auto-set by Railway PostgreSQL plugin)
   - `CORS_ALLOWED_ORIGINS=https://your-vercel-url.vercel.app`
   - Stripe keys, email settings, AWS keys
5. Railway auto-detects the Procfile and deploys

After deploy, run migrations:
```bash
railway run python manage.py migrate
railway run python manage.py createsuperuser
railway run python manage.py import_candidates candidates_data.csv
```

### Frontend → Vercel

1. Push `frontend/` to a GitHub repo
2. Connect repo to Vercel
3. Set environment variables:
   - `NEXT_PUBLIC_API_URL=https://your-railway-url.up.railway.app/api`
   - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...`
4. Deploy

---

## API Endpoints

### Auth (`/api/auth/`)
- `POST /register/` — Register (client or candidate)
- `POST /login/` — Login with email + password
- `POST /request-otp/` — Send OTP to email
- `POST /verify-otp/` — Verify OTP code
- `GET /me/` — Current user info
- `PATCH /profile/` — Update client profile
- `POST /sign-contract/` — Sign service agreement
- `POST /token/refresh/` — Refresh JWT token

### Candidates (`/api/candidates/`)
- `GET /browse/` — Browse approved candidates (paginated, filterable)
- `GET /<id>/` — Candidate detail
- `POST /apply/` — Submit application (multipart)
- `GET /my-application/` — Check application status

### Hiring (`/api/hiring/`)
- `POST /requests/` — Create hiring request
- `GET /requests/` — List hiring requests
- `POST /requests/<id>/shortlist/` — Shortlist candidate (max 3)
- `DELETE /requests/<id>/shortlist/<cid>/` — Remove from shortlist
- `POST /requests/<id>/interview/` — Request interview
- `POST /requests/<id>/confirm/` — Confirm hire
- `GET /employees/` — List employees
- `POST /employees/<id>/replace/` — Request replacement

### Billing (`/api/billing/`)
- `GET /invoices/` — List invoices
- `GET /payments/` — Payment history
- `POST /create-payment-intent/` — Stripe payment intent
- `POST /save-card/` — Save payment method
- `POST /webhook/` — Stripe webhook

### Support (`/api/support/`)
- `GET /tickets/` — List tickets
- `POST /tickets/` — Create ticket
- `POST /tickets/<id>/reply/` — Reply to ticket
- `POST /tickets/<id>/resolve/` — Resolve ticket

### Notifications (`/api/notifications/`)
- `GET /` — List notifications
- `POST /mark-all-read/` — Mark all as read
- `GET /unread-count/` — Unread count

---

## Management Commands

```bash
# Import candidates from CSV
python manage.py import_candidates candidates_data.csv

# Generate monthly invoices
python manage.py generate_monthly_invoices

# Check document expiries
python manage.py check_expiries
```

---

## Pricing (AED)

| Role           | Home  | Office |
|----------------|-------|--------|
| Admin & Sales  | 2,150 | 2,700  |
| 2D Design      | 3,200 | 3,600  |

- Hiring Fee: 300 AED (credited to first month)
- Extra candidate batch: 200 AED per 20 profiles
- Employee Buyout: 5,000 AED


## Stripe Test Cards

When testing payments in **Test Mode**, use the following test card numbers.  
Make sure your Stripe dashboard is in **Test Mode** and you are using your test API keys (`pk_test_...` / `sk_test_...`).

### Successful Payments
| Card Brand | Card Number | Expiry | CVC |
|------------|-------------|--------|-----|
| Visa | `4242 4242 4242 4242` | Any future date | Any 3 digits |
| Visa (Debit) | `4000 0566 5556 5556` | Any future date | Any 3 digits |
| Mastercard | `5555 5555 5555 4444` | Any future date | Any 3 digits |
| Mastercard (2-series) | `2223 0031 2200 3222` | Any future date | Any 3 digits |
| American Express | `3782 8224 6310 005` | Any future date | Any 4 digits |
| Discover | `6011 1111 1111 1117` | Any future date | Any 3 digits |
| JCB | `3566 0020 2036 0505` | Any future date | Any 3 digits |
| UnionPay | `6200 0000 0000 0005` | Any future date | Any 3 digits |

### Declined / Error Scenarios
| Scenario | Card Number | Result |
|----------|-------------|--------|
| Generic decline | `4000 0000 0000 0002` | `card_declined` |
| Insufficient funds | `4000 0000 0000 9995` | `card_declined` – insufficient_funds |
| Lost card | `4000 0000 0000 9987` | `card_declined` – lost_card |
| Stolen card | `4000 0000 0000 9979` | `card_declined` – stolen_card |
| Expired card | `4000 0000 0000 0069` | `expired_card` |
| Incorrect CVC | `4000 0000 0000 0127` | `incorrect_cvc` |
| Processing error | `4000 0000 0000 0119` | `processing_error` |

### 3D Secure / SCA Test Cards (Strong Customer Authentication)
| Scenario | Card Number | Behavior |
|----------|-------------|----------|
| 3DS required (successful) | `4000 0000 0000 3220` | Authentication required → payment succeeds |
| 3DS required (decline) | `4000 0084 0000 1629` | Authentication required → payment declines |
| 3DS optional | `4000 0000 0000 3055` | May or may not require authentication |
| Always requires 3DS | `4000 0027 6000 3184` | Authentication required on every transaction |

> **Note:** For 3DS cards, a popup will appear asking you to authenticate. You can usually click “Complete authentication” or similar to simulate a successful challenge.

### International Test Cards (Country‑Specific)
| Country | Card Number | Brand |
|---------|-------------|-------|
| United Kingdom | `4000 0082 6000 0000` | Visa |
| Canada | `4000 0012 4000 0000` | Visa |
| Australia | `4000 0003 6000 0006` | Visa |
| Germany | `4000 0027 6000 0016` | Visa |
| France | `4000 0025 0000 0003` | Visa |
| Japan | `4000 0039 2000 0003` | Visa |
| Brazil | `4000 0007 6000 0002` | Visa |

### How to Test
1. Ensure your Stripe dashboard is in **Test Mode** (toggle in the top‑right corner).  
2. Use your **test API keys** in the `.env` file.  
3. On the checkout page, enter one of the test card numbers above.  
4. Use any future expiry date, any CVC, and any billing details.  
5. The payment will appear in your Stripe Dashboard under **Test Mode → Payments**.

### Testing Webhooks
If you have Stripe webhooks configured, they will fire in Test Mode as well. Use the Stripe CLI or the Dashboard to verify webhook events.


