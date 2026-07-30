# Kolonow Legal (GitHub Pages)

Static Privacy Policy and Terms of Service for Play Store / App Store listing URLs.

## Pages

| Page | File | Typical URL after Pages is enabled |
|------|------|-------------------------------------|
| Home | `index.html` | `https://<user>.github.io/Kolonow-legal/` |
| Privacy Policy | `privacy-policy.html` | `https://<user>.github.io/Kolonow-legal/privacy-policy.html` |
| Terms of Service | `terms-of-service.html` | `https://<user>.github.io/Kolonow-legal/terms-of-service.html` |

## Deploy with GitHub Pages

```bash
cd /home/sir/Projects/Kolonow-legal
git init
git add .
git commit -m "Add Kolonow privacy policy and terms of service"
gh repo create Kolonow-legal --public --source=. --remote=origin --push
```

Then in the GitHub repo:

1. **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` (or `master`), folder: `/ (root)`
4. Save

After a minute or two the site is live. Use these URLs in Google Play Console:

- Privacy policy: `https://<user>.github.io/Kolonow-legal/privacy-policy.html`
- Terms (if required): `https://<user>.github.io/Kolonow-legal/terms-of-service.html`

## Optional custom domain

In Pages settings, set a custom domain (for example `legal.kolanow.co.ug`) and add the DNS records GitHub shows.

## Notes

- Contact email is `support@kolanow.co.ug` — change it in the HTML files if you use a different address.
- Have a lawyer review before relying on these as final legal documents.
