# Publish Trace support using free GitHub Pages
1. Create a separate **public** repository called `trace-support` on your personal GitHub account. Keep your actual Trace code repo private.
2. Copy only `index.html`, `privacy.html`, `terms.html`, and `style.css` into the public repo.
3. Replace `REPLACE_WITH_PUBLIC_SUPPORT_EMAIL` in index.html with a real monitored contact address before publishing. A dedicated free inbox is enough; do not publish your personal address if you prefer an alias. You may use another genuinely accessible support contact instead if it meets Apple requirements.
4. Repository Settings → Pages → Deploy from a branch → main / (root) → Save. Wait until the HTTPS link works in an incognito browser.
5. Enter the live support root URL and privacy.html URL in App Store Connect. Terms are optional; Apple provides a standard EULA.
6. Configure EXPO_PUBLIC_TRACE_PRIVACY_URL, EXPO_PUBLIC_TRACE_TERMS_URL and EXPO_PUBLIC_TRACE_SUPPORT_URL with the live HTTPS links in your EAS production environment, then rebuild the app. These are public URLs, not secrets.
7. Keep the actual contact and policy accurate; apply statutory rights where applicable. Only publish once the support placeholder is replaced.
