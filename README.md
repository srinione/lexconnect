# ⚖️ LexConnect — India's Legal Services Platform

A full-stack platform connecting people with verified lawyers across India. Inspired by Practo, but built specifically for legal services.

## ✨ Features

- **Lawyer Directory** — Search by city, practice area, and keyword
- **Filtering & Pagination** — 40+ practice areas, 12+ major cities
- **Booking System** — Video / phone / in-person consultations
- **User Authentication** — JWT-based with role separation (client / lawyer / admin)
- **Reviews & Ratings** — Star ratings + review counts
- **Responsive UI** — Polished design with serif typography & gold accents

## 🏗️ Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Backend     | Node.js 20 · Express 4              |
| Database    | PostgreSQL 14+                      |
| Auth        | bcryptjs + JSON Web Tokens          |
| Security    | helmet, cors, express-rate-limit    |
| Frontend    | Vanilla JS · CSS3 · Playfair + DM Sans |
| Deploy      | Railway (Nixpacks)                  |

## 📁 Project Structure

```
lexconnect/
├── backend/
│   ├── src/
│   │   ├── controllers/   # Business logic (lawyers, auth, appointments)
│   │   ├── db/            # Connection pool, migrations, seeds
│   │   ├── middleware/    # JWT auth middleware
│   │   ├── routes.js      # API route definitions
│   │   └── server.js      # Express app entry
│   ├── migrations/        # SQL migrations
│   └── package.json
├── frontend/
│   ├── index.html         # Main page
│   ├── styles.css         # All styling
│   └── app.js             # Client-side API calls
├── railway.json           # Railway deployment config
├── nixpacks.toml          # Build configuration
├── package.json           # Root scripts
└── .env.example
```

## 🚀 Deploying to Railway

### Step 1 — Push to GitHub

```bash
cd lexconnect
git init
git add .
git commit -m "Initial LexConnect commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/lexconnect.git
git push -u origin main
```

### Step 2 — Create Railway Project

1. Sign in at <https://railway.app>
2. Click **New Project → Deploy from GitHub repo**
3. Select your `lexconnect` repository

### Step 3 — Add PostgreSQL

1. Inside your project, click **+ New → Database → Add PostgreSQL**
2. Railway automatically creates a `DATABASE_URL` variable and links it to your service.

### Step 4 — Set Environment Variables

In your service's **Variables** tab, add:

| Variable     | Value                                            |
|--------------|--------------------------------------------------|
| `JWT_SECRET` | A long random string (`openssl rand -base64 32`) |
| `NODE_ENV`   | `production`                                     |
| `CORS_ORIGIN`| `*` (or your custom domain)                      |

> `DATABASE_URL` and `PORT` are injected automatically by Railway.

### Step 5 — Deploy

Railway auto-deploys on git push. On first boot, the `postinstall` script runs migrations and seeds the database with 12 sample lawyers, 12 practice areas, and 12 Indian cities.

### Step 6 — Visit Your App

Railway gives you a public URL like `https://lexconnect-production.up.railway.app`. Open it and you're live!

## 🔧 Local Development

```bash
# 1. Start a local Postgres (Docker)
docker run --name lex-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16

# 2. Install backend deps
cd backend
npm install

# 3. Create .env
cat > .env <<'EOF'
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
JWT_SECRET=local-dev-secret
NODE_ENV=development
PORT=3000
EOF

# 4. Run migrations and seed
npm run migrate
npm run seed

# 5. Start dev server
npm run dev
```

Visit <http://localhost:3000>.

## 🔌 API Reference

### Public
- `GET  /api/health` — Health check
- `GET  /api/lawyers?city=&practice_area=&search=&page=&limit=&sort=`
- `GET  /api/lawyers/:id` — Lawyer profile with reviews
- `GET  /api/lawyers/stats/overview` — Homepage statistics
- `GET  /api/practice-areas` — All practice areas with counts
- `GET  /api/cities` — All cities with lawyer counts
- `POST /api/appointments` — Book a consultation (auth optional)
- `POST /api/auth/register` — Create account
- `POST /api/auth/login` — Login

### Authenticated (Bearer token)
- `GET  /api/auth/me` — Current user
- `GET  /api/appointments/mine` — User's bookings

## 🔑 Demo Credentials

After seeding:
- **Admin** — `admin@lexconnect.in` / `admin123`
- **Lawyers** — `<slug>@lexconnect.in` / `lawyer123` (e.g. `ananya.sharma@lexconnect.in`)

## 📝 License

MIT — Built as a demonstration project.
