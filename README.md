# Personal Portfolio (Cloudflare Pages)

A fast, zero-build static portfolio built with plain HTML, CSS, and vanilla JavaScript.

## Customize Before Deploying

Search for `REPLACE:` in `index.html` to update your personal details:

1. **Name:** Replace `Your Name` in the `<title>`, header brand, hero heading, and footer.
2. **Photo:** Drop your portrait into `assets/` (for example `assets/photo.jpg`) and update the `src` on `<img class="profile-photo">` in `index.html`.
3. **Telegram:** Replace `https://t.me/yourusername` (appears in the header, hero, and contact section) with your real Telegram link.
4. **Email & Socials:** Update `data-email="you@yourdomain.com"`, plus your GitHub and LinkedIn URLs.
5. **Project Links:** Add your live URLs and GitHub repo links to the project cards (or remove any `<a>` links you don't want shown).

## Deploy to Cloudflare Pages

### Option A: Connect a Git Repo (Recommended)
1. Push this folder to a GitHub or GitLab repository.
2. Open the **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select your repository.
4. Leave **Build command** empty and set **Build output directory** to `/`.
5. Click **Save and Deploy**.
6. Under **Custom domains**, add your purchased domain and follow the DNS prompt (automatic if your domain is already on Cloudflare).

### Option B: Direct Upload
1. Open **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Drag and drop this folder (containing `index.html`, `styles.css`, `main.js`, and `assets/`).
3. Deploy and attach your custom domain under **Custom domains**.
