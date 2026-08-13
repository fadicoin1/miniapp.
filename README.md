# Fadicoin Telegram Mini App

Fadicoin is a browser-based Telegram Mini App packaged as a static HTML application.

## Repository structure

```text
fadicoin-github-ready/
├── index.html
├── README.md
├── .gitignore
└── .nojekyll
```

## Deploy with GitHub Pages

1. Create a new GitHub repository, for example `fadicoin-miniapp`.
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save.
6. GitHub will provide an HTTPS Pages URL similar to:
   `https://YOUR-USERNAME.github.io/fadicoin-miniapp/`
7. Open the URL in a browser and test the application.
8. Use the HTTPS URL as the Web App URL in Telegram BotFather.

## Deploy with Vercel

This is a static site and does not require a build command.

- Framework preset: **Other**
- Build command: leave empty
- Output directory: `.`
- Root directory: repository root

## Deploy with Netlify

Drag the repository folder into Netlify's manual deployment area, or connect the GitHub repository.

- Build command: none
- Publish directory: `.`

## Telegram Mini App

After deployment, configure the resulting HTTPS URL in **@BotFather** for `@fadicoins_Bot`.

The deployed URL must be publicly accessible over HTTPS.

## Important

This package contains the supplied Fadicoin HTML application. No backend, database,
server-side API, or payment system has been added to the supplied application.

If persistent user balances, referrals, leaderboards, withdrawals, authentication,
or server-side anti-cheat are required, a backend will need to be added separately.
