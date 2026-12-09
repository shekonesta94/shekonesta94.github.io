# Nesta Automation — Public Website (nestaautomation.com)

Public homepage, privacy policy, terms and data-deletion pages, hosted free on **GitHub Pages** with the custom domain **nestaautomation.com** (see `CNAME`). Old `shekonesta94.github.io` links redirect to the custom domain automatically.
Required by Google Cloud to switch OAuth apps to **In production** (stops Google credentials in n8n from expiring every 7 days).

## Live URLs
| Page | URL |
|---|---|
| Homepage | https://nestaautomation.com |
| Privacy Policy | https://nestaautomation.com/privacy.html |
| Terms & Conditions (Nesta Automation, AR + EN) | https://nestaautomation.com/terms/ |
| Data Deletion (AR + EN, used by the Meta app) | https://nestaautomation.com/data-deletion/ |

## Files
| File | Purpose |
|---|---|
| `index.html` | Homepage (AR + EN, language toggle in `assets/site.js`) |
| `terms/index.html` | Terms & Conditions (AR + EN) |
| `privacy.html` | Privacy policy (AR + EN): Nesta WhatsApp/Meta app + Google Drive/Sheets access (Limited Use section kept for Google OAuth) |
| `data-deletion/index.html` | How users request deletion of their data (Meta app requirement) |
| `404.html` | Not-found page (AR + EN) |
| `robots.txt`, `sitemap.xml` | Search-engine files; add any new page to `sitemap.xml` |
| `CNAME` | Custom domain: nestaautomation.com |
| `README.md` | This guide |

## Where these URLs are used
Google Cloud Console → **APIs & Services → OAuth consent screen (Google Auth Platform)**:
- **Branding**
  - Application home page → `https://nestaautomation.com`
  - Application privacy policy link → `https://nestaautomation.com/privacy.html`
  - Authorized domains → `nestaautomation.com`
  - App logo → leave EMPTY (a logo forces Google verification)
- **Audience** → Publish app → Confirm → status becomes **In production**
- Then in n8n: **Reconnect** every Google credential once (old Testing tokens still expire).

## How to edit
1. Open the file on github.com → pencil icon (Edit).
2. Change the text → **Commit changes**.
3. The live site updates within 1–2 minutes.

## Checklist for each new client
- [ ] Google Cloud project for the client (or reuse yours)
- [ ] Branding filled with these two URLs (or the client's own site)
- [ ] Publish app → In production
- [ ] Connect Google credentials in n8n after publishing

Contact: hishamfthi.business@gmail.com
Backup copy: Google Drive → `Hisham Automation / 01 - Website & Privacy Policy`
