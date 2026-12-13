# Saferoad Super App — Privacy Policy

Static, bilingual (English / العربية) Privacy Policy website for the **Saferoad Super App**,
provided by **Saferoad Company** (<https://www.saferoad.com.sa>). Built for submission to the
Apple App Store and Google Play, with Saudi PDPL considerations.

## Contents

| File | Purpose |
|------|---------|
| `index.html` | The policy. English + Arabic, with a language switcher and RTL support. |
| `styles.css` | Brand-colored, responsive, accessible styles (no external fonts/scripts). |
| `assets/` | Saferoad logo and icon. |
| `.nojekyll` | Serves the site as-is on GitHub Pages. |

No cookies, trackers, analytics, or external dependencies are used by this site.

## How the content was prepared

The policy was written from an audit of the Saferoad Super App source (dependencies,
Android manifest, iOS `Info.plist`, API integrations and in-app activity logging). No data
practices, third parties, retention periods, or security guarantees were invented.

## Company information

Contact details (support email, phone, location) and the SDAIA/PDPL references were taken
from the official Saferoad website (<https://www.saferoad.com.sa> and its privacy policy page).
Retention and international-transfer sections use general, accurate wording; the account-deletion
section directs users to their organization administrator or Saferoad support, consistent with the
enterprise (organization-managed) account model.

## Local preview

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000
```

then visit <http://localhost:8000>.

## Deployment

Hosted on GitHub Pages from the `main` branch, root directory.
