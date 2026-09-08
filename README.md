# AAAGym

**Find a gym. Pin a visit. Show up.**

AAAGym is a live register of independent gyms — not a chain site, not a template. Members browse real floors. Owners publish the room: facilities, prices, FAQs, and a cover photo. One NestJS API sits behind both doors.

---

## What you can do today

| Member | Owner |
| --- | --- |
| Create an account and sign in | Create an owner account and sign in |
| Search gyms by name, city, or street | Publish a gym page |
| Open a gym: photos, services, plans, FAQs | Edit that page later (not create-only) |
| Pin gyms to a personal visit list | Upload a cover image |
| Message the desk | Remove the listing |
| Change email, username, password | Same account controls |
| Log out or delete the account | Log out or delete the account |

Contact messages hit `POST /contact` (stored/logged on the API). Visit lists live in the browser for that device. There is no payment flow yet — membership prices are listed, not charged.

---

## Stack

```
Frontend   HTML · CSS · JS     →  Vercel
API        NestJS 10 · JWT     →  Render / Railway / Docker
Data       MySQL · TypeORM
Uploads    backend/uploads     →  persist this disk in production
```

```
gymIman/
├── frontend/          landing, member app, owner studio
│   ├── index.html
│   ├── css/app.css
│   ├── js/            API client, auth, chrome
│   ├── user/          explore · gym · visits · desk · account
│   └── owner/         studio · account
├── backend/           NestJS API
├── vercel.json        frontend rewrites
└── Dockerfile         API image
```

---

## Run locally

You need **Node 18+** and **MySQL**. Your `backend/.env` is already in place.

**1. Create the database once** (MySQL shell or Workbench):

```sql
CREATE DATABASE IF NOT EXISTS aaagym CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

If root has a password, put it in `backend/.env` as `DATABASE_PASSWORD`.

**2. API** — terminal 1:

```powershell
cd C:\Users\Ibrahim\OneDrive\Desktop\gym\gymIman\backend
npm install
npm run start:dev
```

Wait until you see `AAAGym API listening on http://localhost:3000`.

**3. Site** — terminal 2:

```powershell
cd C:\Users\Ibrahim\OneDrive\Desktop\gym\gymIman
npx --yes serve frontend -p 5500
```

Open **http://localhost:5500**

| Check | URL |
| --- | --- |
| Site | http://localhost:5500 |
| API health | http://localhost:3000/health |

On localhost the site talks to `http://localhost:3000` automatically.

---

## Deploy

1. **API** — ship `backend/` (Dockerfile or `npm run start:prod`). Set `NODE_ENV=production`, `JWT_SECRET`, MySQL, `PORT`, and `FRONTEND_URL` to your Vercel origin.
2. **Site** — deploy this repo to Vercel. `vercel.json` maps `/` to `frontend/index.html`.
3. **Wire the API** — in `frontend/js/config.js` set `productionApi` to the live API URL, or add:

```html
<meta name="api-base" content="https://your-api.example.com">
```

Keep a persistent volume for `backend/uploads`. In production TypeORM `synchronize` is off — apply schema changes with SQL/`ALTER TABLE` when you add columns.

---

## API

| Method | Path | Who |
| --- | --- | --- |
| `GET` | `/health` | public |
| `POST` | `/contact` | public |
| `POST` | `/auth/register` | public |
| `POST` | `/auth/login` | public |
| `GET` | `/auth/me` | JWT |
| `PATCH` | `/auth/change-email` | JWT |
| `PATCH` | `/auth/change-username` | JWT |
| `PATCH` | `/auth/change-password` | JWT |
| `DELETE` | `/auth/delete-account` | JWT |
| `GET` | `/gym?q=` | public |
| `GET` | `/gym/:id` | public |
| `GET` | `/gym/my-gym` | owner |
| `POST` | `/gym/create` | owner |
| `PATCH` | `/gym/update/:id` | owner |
| `POST` | `/gym/upload-image` | owner |
| `DELETE` | `/gym/:id` | owner |

---

Private project.
