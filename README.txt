RK CAPITAL CRM — GITHUB EDITION

FILES
- index.html : app structure
- style.css  : premium responsive design
- script.js  : CRM logic and local browser storage

RUN
Open index.html in a browser, or upload all three files to one GitHub repository and enable GitHub Pages.

IMPORTANT DATA NOTE
This edition preserves the original localStorage key (rkcapital_crm_v1). However, a GitHub Pages URL is a different browser origin from a local HTML file, so old local data will not automatically appear there. On your laptop, open the old CRM and click Export Backup. Then open the new GitHub Pages CRM and click Import Backup to migrate those records.

GitHub Pages stores and hosts the CODE only. This edition still stores records in the browser's localStorage. It does NOT sync records between laptop and mobile or between staff accounts. For multi-device sync and staff logins, connect a secure backend such as Supabase or Firebase with authentication and database access rules.

Before switching devices or browsers, use Export Backup in the app. Do not upload client financial data or backup JSON files to a public GitHub repository.
