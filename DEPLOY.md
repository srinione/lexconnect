# 🚀 Deploy LexConnect — Quick Reference

## 1️⃣ Push to GitHub (one-time, ~30 seconds)

```bash
cd lexconnect

# Create a new repo on GitHub first (web UI or `gh` CLI):
#   https://github.com/new  →  name: "lexconnect", keep it Public or Private

git init
git add .
git commit -m "Initial LexConnect commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/lexconnect.git
git push -u origin main
```

If you have the GitHub CLI:
```bash
gh repo create lexconnect --public --source=. --remote=origin --push
```

## 2️⃣ Deploy to Railway (~2 minutes)

1. Go to <https://railway.app> and sign in with GitHub
2. **New Project** → **Deploy from GitHub repo** → pick `lexconnect`
3. Inside the project: **+ New** → **Database** → **Add PostgreSQL**
   - This auto-injects `DATABASE_URL` into your service
4. Click your service → **Variables** tab → add:

   | Key           | Value                                              |
   |---------------|----------------------------------------------------|
   | `JWT_SECRET`  | Run `openssl rand -base64 32` to generate          |
   | `NODE_ENV`    | `production`                                       |

5. Click **Settings** → **Generate Domain** to get a public URL
6. Wait ~60 seconds for the first deploy to finish

## 3️⃣ Verify

Visit your Railway URL — the homepage should load with 12 seeded lawyers.

- `/api/health` → `{"status":"ok",...}`
- `/api/lawyers` → array of 12 lawyers
- Login with `admin@lexconnect.in` / `admin123`

## 🔁 Updates

Any `git push` to `main` redeploys automatically.

## 🛠️ Troubleshooting

| Symptom | Fix |
|--------|-----|
| 503 on first load | Database still seeding — wait 30s and refresh |
| `DATABASE_URL` missing | Reattach the PostgreSQL plugin in Railway |
| Migrations didn't run | Check Deploy logs; postinstall runs them |
| CORS errors | Set `CORS_ORIGIN` to your domain |
