# Deploying Your Portfolio — GitHub → Vercel → Custom Domain

A complete walkthrough, from a folder on your computer to a live site at `yourname.com`.

---

## Overview of the path

```
Your folder  →  GitHub repo  →  Vercel (free hosting)  →  Custom domain
```

Estimated time: about 30–45 minutes the first time. After that, updates take seconds — just save the file and Vercel auto-deploys.

---

## Part 1 — Prepare your project

You already have everything you need in the `outputs` folder:

- `index.html`
- `assets/` folder (with your photos when you add them)
- `README.txt`
- `DEPLOY.md` (this file)

No build step is required — it's pure HTML + Tailwind via CDN.

**Optional but recommended:** create a `.gitignore` file to keep junk out of your repo. Inside the outputs folder, create a plain text file named `.gitignore` with this content:

```
.DS_Store
Thumbs.db
*.log
node_modules/
.vscode/
.idea/
```

---

## Part 2 — Push to GitHub

### 2.1 Sign up for GitHub (if you don't have an account)

1. Go to **https://github.com**
2. Sign up with your email (`tundagjastinemarie@gmail.com` is fine).
3. Pick a username — this will be part of your public profile URL. Something like `jastinetundag` or `jastinemarie` works.

### 2.2 Install Git

- **Mac:** open Terminal and type `git --version`. If it prompts you to install developer tools, accept.
- **Windows:** download from **https://git-scm.com/download/win** and install with defaults.

### 2.3 Create a new repository on GitHub

1. After logging in, click the **+** icon (top-right) → **New repository**.
2. Repository name: `portfolio` (or `jastine-portfolio`).
3. Description: "My personal portfolio website."
4. Set it to **Public** (Vercel's free plan requires public OR allows private — public is simplest).
5. **Do NOT** check "Initialize with README" (you already have files).
6. Click **Create repository**.

GitHub will show you a page with setup commands. Keep that tab open.

### 2.4 Push your folder to GitHub

Open Terminal (Mac) or Git Bash (Windows). Navigate to your portfolio folder:

```bash
cd ~/Downloads/outputs
# or wherever your portfolio folder lives
```

Then run these commands one at a time. Replace `YOUR_USERNAME` with your actual GitHub username:

```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```

The first push will ask you to authenticate. GitHub no longer accepts passwords from the CLI, so use one of these:

- **GitHub Desktop app** (https://desktop.github.com) — easiest, no terminal needed.
- **Personal Access Token** — Settings → Developer settings → Personal access tokens → Generate new token (classic), give it `repo` scope, paste it as the password.

Refresh your GitHub repo page — your files should now be there.

---

## Part 3 — Deploy to Vercel

### 3.1 Sign up for Vercel

1. Go to **https://vercel.com**.
2. Click **Sign Up** → **Continue with GitHub**.
3. Authorize Vercel to access your GitHub.
4. Pick the **Hobby** (free) plan — it's perfect for personal portfolios.

### 3.2 Import your repo

1. From the Vercel dashboard, click **Add New…** → **Project**.
2. Find `portfolio` in the list of your GitHub repositories.
3. Click **Import**.

### 3.3 Configure & deploy

Vercel will show a configuration screen:

- **Project Name:** anything you like (e.g. `jastine-portfolio`).
- **Framework Preset:** select **Other** (since it's plain HTML).
- **Root Directory:** leave as `./`.
- **Build Command:** leave empty.
- **Output Directory:** leave empty.

Click **Deploy**.

About 30 seconds later, you'll have a live URL like:

`https://jastine-portfolio.vercel.app`

Share that link with anyone. It's already HTTPS, fast, and globally cached.

### 3.4 How updates work from now on

Whenever you change the site:

```bash
git add .
git commit -m "Update homepage copy"
git push
```

Vercel auto-detects the push and redeploys in seconds.

---

## Part 4 — Buy a domain

You can use any registrar. My recommendations, in order:

| Registrar | Why | Approx Price |
| --- | --- | --- |
| **Porkbun.com** | Cheapest, clean UI, free WHOIS privacy, free email forwarding | ~$10/yr (.com) |
| **Namecheap.com** | Very popular, reliable, easy DNS | ~$13/yr (.com) |
| **Cloudflare.com** | At-cost (no markup), requires Cloudflare account | ~$10/yr (.com) |

### Suggested domain names

- `jastinemarie.com`
- `jastinetundag.com`
- `jasietundag.com`
- `jastine.design` (a bit pricier, ~$40/yr, but very designer-y)
- `jastine.dev` (~$15/yr, signals you code too)

Check availability on any of the registrar sites above. Buy whichever resonates — the `.com` is usually the safest, most trustworthy choice for clients.

### Tips when buying

- Skip the upsells (Premium DNS, site builder, web hosting) — Vercel handles all that.
- Enable **WHOIS Privacy** (free at Porkbun & Cloudflare, small fee elsewhere). Hides your home address from public records.
- Buy for 1 year first; you can always renew.

---

## Part 5 — Connect your domain to Vercel

### 5.1 Add the domain in Vercel

1. In Vercel, open your project → **Settings** → **Domains**.
2. Type your domain (e.g. `jastinetundag.com`) → **Add**.
3. Vercel will show you the DNS records to configure. Keep this tab open.

You'll usually see something like:

```
Type   Name   Value
A      @      76.76.21.21
CNAME  www    cname.vercel-dns.com
```

### 5.2 Add those records at your registrar

1. Log into your registrar (Porkbun/Namecheap/etc.).
2. Find your domain → **DNS** or **Manage DNS**.
3. Delete any existing A records on `@` (the root) and any parking-page records.
4. Add the records exactly as Vercel showed:

   - **A record** — Host: `@`, Value: `76.76.21.21`
   - **CNAME record** — Host: `www`, Value: `cname.vercel-dns.com`

5. Save.

### 5.3 Wait for DNS to propagate

DNS changes can take anywhere from 5 minutes to a few hours (rarely up to 48). You can check status at **https://dnschecker.org**.

Once Vercel detects the records, it will:

- Mark the domain as **Valid**.
- Automatically issue a free SSL certificate (HTTPS) from Let's Encrypt.
- Start serving your portfolio at `https://jastinetundag.com` (or whatever you bought).

### 5.4 Force `www` ↔ root redirect

In Vercel → Settings → Domains, you'll see options to set one as the primary. Recommendation: set the bare domain (`jastinetundag.com`) as primary and let `www.jastinetundag.com` redirect to it. (Or vice versa — just pick one.)

---

## Part 6 — Optional polish

- **Custom 404 page** — Create `404.html` in the root, push to GitHub, Vercel uses it automatically.
- **Open Graph image** — Add a 1200×630 PNG at `assets/og.png` and reference it in `<meta property="og:image">` so links unfurl nicely on LinkedIn/Facebook/Twitter.
- **Google Analytics or Plausible** — Add a tracking script in `<head>` to see visitors.
- **Custom email** at your domain (e.g. `hello@jastinetundag.com`):
  - **Free:** use registrar email forwarding (Porkbun & Cloudflare offer this) to forward `hello@yourdomain.com` to your Gmail.
  - **Paid:** Google Workspace (~$6/month) for a real inbox.

---

## Troubleshooting

**"Permission denied" when pushing to GitHub.**
You're not authenticated. Use GitHub Desktop or a Personal Access Token (instructions in Part 2.4).

**Vercel deploy succeeds but shows a blank page.**
Make sure `index.html` is at the root of the repo, not inside a subfolder.

**Photos don't show up.**
The `assets/` folder must be committed to GitHub. Run `git status` — if it's "untracked," do `git add assets && git commit -m "add photos" && git push`.

**Domain still showing registrar's parking page.**
DNS hasn't propagated yet. Wait 30 minutes, then try an incognito window. If it's been hours, double-check the DNS records match exactly.

**HTTPS not working.**
Vercel auto-issues the certificate within a few minutes of DNS resolving. If it's stuck for >1 hour, click **Refresh** next to the domain in Vercel.

---

## Quick reference — daily workflow

```bash
# Edit your portfolio files locally...

# Then push your changes:
git add .
git commit -m "What you changed"
git push

# Vercel deploys automatically in ~30s.
```

That's it. Your portfolio is now a real production site.

Good luck — and congrats in advance on landing those international clients.
