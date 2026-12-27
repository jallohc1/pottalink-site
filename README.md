# pottalink-site

The public website for Pottalink at https://pottalink.com: home page, terms of use, SMS terms and privacy policy. Plain HTML and CSS, served by GitHub Pages from the `main` branch. No build step, no JavaScript.

- **The home page** (`index.html`) has its own stylesheet, `assets/home.css`, in the Pottalink brand: the Linked P mark (`assets/pottalink-mark.svg`, also the favicon), teal `#1E5A6E` and amber `#F2A93B` (hha-app, `packages/design-tokens/brand/`). Designed on the canvas "Pottalink landing page" (Dec 5–7, 2026). While the app is tested with the Houston Haalipular Association, the page speaks to HHA's members only and doesn't invite other communities; a version for other communities comes after testing and feedback. Its phone picture shows a question to the bylaws but no answer, so it puts no invented facts in HHA's name.
- **The other pages** (terms of use, SMS terms, privacy policy, 404) keep `assets/style.css`.
- **Fonts** are served from this site, so visitors' browsers call no font service: Inter (400, 500, 600) and Space Grotesk (600), Latin subset, from Fontsource 5.3.0, in `assets/fonts/` with their SIL Open Font License files.

| Page | File |
| --- | --- |
| https://pottalink.com/ | `index.html` (styles: `assets/home.css`) |
| https://pottalink.com/terms/ | `terms/index.html` |
| https://pottalink.com/sms-terms/ | `sms-terms/index.html` |
| https://pottalink.com/privacy/ | `privacy/index.html` |
| https://pottalink.com/.well-known/assetlinks.json | `.well-known/assetlinks.json` |
| https://pottalink.com/logos/hha-1.png | `logos/hha-1.png` |

The SMS terms and privacy policy are referenced by the AWS SMS spending-limit request and the US toll-free number registration. Their wording (opt-in text, STOP and HELP, "not shared with third parties") is what carriers check, so change them with care and keep the app's consent checkbox text identical to the one quoted on `/sms-terms/`.

Members agree to the terms of use in the app before their first chat (hha-app, ADR 0050). An important change needs a new version date on `/terms/` and a new entry in hha-app's `TERMS_VERSIONS` (`packages/business-logic/src/terms.ts`), so everyone is asked again. Publish the page first: the app links to it.

`logos/` holds the logos the app shows for a community. An officer pastes the picture's address into Community settings on the admin website (hha-app, ADR 0025). `hha-1.png` is the Houston Haalipular Association's own logo made smaller (288 × 288, from hha-app's `packages/design-tokens/brand/hha-logo.png`), never redrawn or recoloured. Phones keep a picture once they have it, so a changed logo gets a new file name (`hha-2.png`), and the old file stays until no community uses it.

`CNAME` sets the custom domain; `.nojekyll` tells GitHub Pages to serve the files as they are (it also makes Pages serve the `.well-known` folder). DNS records for pottalink.com are in Route 53 in the AWS account that holds the domain.

## App links for passkeys

Passkeys belong to pottalink.com, and the shared Pottalink app uses them too (hha-app, ADR 0019, ADR 0022 and ADR 0040). Android checks `/.well-known/assetlinks.json` before an app may use this domain's passkeys:

- It must answer `200` with `Content-Type: application/json`, with no redirect.
- `delegate_permission/common.get_login_creds` lets the listed app use pottalink.com's sign-in credentials, passkeys included. `handle_all_urls` (Android App Links, opening pottalink.com links in the app) is not granted.
- Listed app: `com.pottalink.app`, the one shared app for every community, signed by its EAS upload key (SHA-256 `26:23:FC:86:…:05:0C:F1`; full value in hha-app ADR 0040). It replaced `com.pottalink.hha` (ADR 0022) before any store release. When the app is on Google Play, the Play app signing key's SHA-256 is added to the same `sha256_cert_fingerprints` list. A community that later publishes its own app gets its own entry.
- Check what Google reads: `https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://pottalink.com&relation=delegate_permission/common.get_login_creds`

The iOS file (`/.well-known/apple-app-site-association`) is added once there is an Apple Team ID.

Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000.
