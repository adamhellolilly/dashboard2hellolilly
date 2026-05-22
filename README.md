# HelloLilly Marketing Dashboard

Live Facebook Ads performance dashboard. Deploys to Vercel for free in ~2 minutes.

---

## Deploy to Vercel (step by step)

### What you need
- A free [GitHub](https://github.com) account
- A free [Vercel](https://vercel.com) account

---

### Step 1 — Put the project on GitHub

1. Go to [github.com/new](https://github.com/new)
2. Name the repo `hellolilly-dashboard`, set it to **Private**, click **Create repository**
3. Upload the files — click **uploading an existing file** on the next screen
4. Drag and drop the entire `hellolilly-dashboard` folder contents (all files and folders), click **Commit changes**

---

### Step 2 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **Add New → Project**
3. Find `hellolilly-dashboard` in the list and click **Import**
4. Leave all settings as default, click **Deploy**
5. Wait ~30 seconds — Vercel will give you a live URL like `hellolilly-dashboard.vercel.app`

---

### Step 3 — Add your Facebook credentials (important!)

The app needs your Facebook token and ad account ID as **environment variables** (never hardcoded).

1. In your Vercel project, go to **Settings → Environment Variables**
2. Add these two variables:

| Name | Value |
|------|-------|
| `FB_ACCESS_TOKEN` | Your Facebook access token (the long string starting with EAAM…) |
| `FB_AD_ACCOUNT_ID` | `act_558307938472540` |

3. Click **Save**, then go to **Deployments** and click **Redeploy** to apply the variables

---

### Step 4 — Share with colleagues

Send them your Vercel URL (e.g. `hellolilly-dashboard.vercel.app`). That's it — no login required, data updates automatically on every page load.

---

## Updating the access token

Facebook tokens expire after ~60 days. When they do:
1. Generate a new token from [developers.facebook.com/tools/explorer](https://developers.facebook.com/tools/explorer)
2. Go to Vercel → Settings → Environment Variables → update `FB_ACCESS_TOKEN`
3. Redeploy

## Project structure

```
hellolilly-dashboard/
├── api/
│   └── campaigns.js      ← Serverless function (fetches Facebook API server-side)
├── public/
│   └── index.html        ← Dashboard frontend
├── vercel.json           ← Routing config
├── package.json
└── README.md
```
