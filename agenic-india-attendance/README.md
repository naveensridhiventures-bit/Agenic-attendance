# Agenic Agritech India Pvt Ltd — Attendance App

Rebranded copy of the Sridhi attendance app with every feature kept: QR attendance with GPS, bulk marking,
attendance password, HR & employee dashboards, leave/permissions, salary & payslips, deductions,
driver KM logs, WhatsApp absentee alerts, announcements, home hero media, PDF/report export,
5 PM daily email report, PWA install and dark mode.

It is NOT connected to Sridhi's data. Connect it to Agenic's own accounts:

1. **Google Sheet** – create a new Google Sheet for Agenic. Copy its ID from the URL.
2. **Apps Script** – in the sheet: Extensions → Apps Script, paste `google-apps-script/Code.gs`.
   - Set `SHEET_ID` (top of file) to the sheet ID.
   - Set `ALERT_EMAILS` to the HR emails that get the 5 PM report.
   - Deploy → New deployment → Web app → Execute as **Me**, access **Anyone**. Copy the Web App URL.
   - In the Apps Script editor run `installMonthlyTrigger` (creates next month's tabs) and `installAttendanceReminderTrigger` (5 PM daily email) once each.
3. **Cloudinary** (optional, for home-page images/videos) – free account, create an **unsigned** upload preset `agenic-hero`.
4. **Env vars** – copy `.env.example` to `.env` (or add them in Vercel → Settings → Environment Variables):
   ```
   VITE_WEB_APP_URL=<your web app URL>
   VITE_CLOUDINARY_CLOUD_NAME=<cloud name>
   VITE_CLOUDINARY_PRESET=agenic-hero
   ```
5. **Run / deploy**
   ```
   npm install
   npm run dev      # local
   npm run build    # production build in dist/
   ```
   Push to a new GitHub repo and import it in Vercel (`vercel.json` is already set up).

Default attendance password is `1234` — change it from the HR dashboard after the first login.
