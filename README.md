# PrivacyPolicy (public)

This folder holds **public legal and policy documents** for Botforge / DexPods products.  
Publish these files to a **public HTTPS URL** for Google Play, App Store, website footers, and SEO.

## Layout

```
PrivacyPolicy/
├── README.md                 ← this file
└── GooglePlayStore/
    └── dexpods.txt           ← DexPods Android app privacy policy (plain text)
```

Add more products as needed, for example:

- `GooglePlayStore/<app-id>.txt`
- `Website/terms-of-service.txt`

## Google Play Console

1. Host `GooglePlayStore/dexpods.txt` at a stable **HTTPS** URL (see below).
2. In Play Console → **App content** → **Privacy policy**, paste that URL.
3. Package name: `com.botforge.dexpods`

## Recommended hosting (pick one)

### GitHub Pages (good for SEO + free HTTPS)

1. Create a **public** repo (e.g. `botforge-policies` or use this monorepo’s `gh-pages` branch).
2. Copy `PrivacyPolicy/GooglePlayStore/dexpods.txt` to the site root or `/dexpods/privacy-policy.txt`.
3. Enable GitHub Pages (Settings → Pages → branch `main` / folder `/docs` or `gh-pages`).
4. Policy URL example:  
   `https://<org>.github.io/<repo>/GooglePlayStore/dexpods.txt`

### Firebase Hosting

1. Add a `public/policies/` folder in a Firebase Hosting project.
2. Deploy: `firebase deploy --only hosting`
3. Policy URL example:  
   `https://dexpods.page.link` is for deep links; use a dedicated host such as  
   `https://<project>.web.app/policies/dexpods.txt`

### Raw GitHub URL (quick, less ideal for SEO)

`https://raw.githubusercontent.com/<org>/<repo>/<branch>/PrivacyPolicy/GooglePlayStore/dexpods.txt`  
Works in Play Console; prefer a proper HTML or branded page for users and search engines.

## SEO tips

- Use a **canonical** URL in Play Console and on your website (same link everywhere).
- Prefer `https://` on your own domain or `*.github.io` / `*.web.app`.
- Keep filenames stable (`dexpods.txt`); update content in place rather than renaming.
- Link to the policy from [dexpods.page.link](https://dexpods.page.link) or your marketing site footer.

## Contact

Policy questions: **botforgerobotics@gmail.com**

## Last updated

Documents in this folder should include an **Effective date** inside each file. Refresh when app permissions or data practices change.
