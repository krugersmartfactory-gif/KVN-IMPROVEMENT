KVN PPE Management – GitHub Pages Wrapper
This repository contains a lightweight GitHub Pages landing page for the existing
KVN PPE Management Google Apps Script web application.
Files
`index.html` – redirects visitors to the existing Google Apps Script web app.
`404.html` – redirects unknown GitHub Pages paths back to the application.
`README.md` – setup instructions.
Important architecture note
GitHub Pages is only the public landing/redirect layer. The application backend,
Google Sheets data, authentication, manager approval, HR issuance, inventory and
transaction history remain on Google Apps Script.
Application URL:
https://script.google.com/a/macros/krugersf.com/s/AKfycbzUJM8iYKwAKbYm9ZrotOOLhU5glFcKwkhBFzP01u2RCt4UiAakVtUIs8_aUMysU_GU/exec
Publish with GitHub Pages
Create a GitHub repository, for example `kvn-ppe-management`.
Upload `index.html`, `404.html` and `README.md` to the repository root.
Open Settings → Pages.
Under Build and deployment, choose Deploy from a branch.
Select branch `main` and folder `/ (root)`, then save.
Wait for GitHub Pages to publish the site.
Open the GitHub Pages URL shown in Settings → Pages.
Google Apps Script deployment
The Google Apps Script web app must remain deployed and accessible to the intended
users. If the script deployment is changed, update the URL in both `index.html`
and `404.html`, then commit the changes to GitHub.
Troubleshooting
If users see a Google sign-in or access-denied page, check the Apps Script
deployment access settings and the user's Google Workspace permissions.
GitHub Pages cannot bypass Google authentication or grant access to the
underlying spreadsheet.
This wrapper does not package the Apps Script backend into a standalone
executable or Android APK.
