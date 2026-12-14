# Google Sheet Send — Setup (one time, about 5 minutes)

SiteLog v16 can send records directly to your **ENASS Site Backup** Google Sheet.
Internet is required when sending. If offline, the send is queued on the device and retries when back online.
Sending the same date/records again **updates** rows by Record ID — it does not duplicate them.

## Steps

1. Open your **ENASS Site Backup** Google Sheet.
2. Menu: **Extensions → Apps Script**.
3. Delete any sample code, paste all of `google_apps_script.gs`, and save.
4. In Apps Script: **Project Settings (gear) → Script Properties → Add script property**
   - Property: `SITELOG_TOKEN`
   - Value: invent a long private token (for example 24+ random characters). Keep it private.
5. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone** (the token protects it; without the token requests are rejected)
6. Authorize when Google asks, then copy the **Web app URL** ending in `/exec`.
7. In SiteLog: **Menu (☰) → Google Sheet Backup & Connection (or Sync tab → green Google Sheet Connection button)**
   - Paste the Web App URL
   - Paste the same token
   - Tap **Save Settings**
8. Test: choose a date → **Send Date to Google Sheet**. Check the sheet tabs.
   Then send the same date again — row counts should not increase (rows update in place).

## Notes

- URL + token are stored only in this device's browser storage. They are **not** included in Excel/JSON backup, restore, or Firebase sync. Set them again on a new device.
- Tabs used: Daily Summary, Work Progress, Attendance & Wages, Expenses & Income,
  Orders & Store, Rework Pending Excluded, Raw Daily Notes, plus Locations and Tile Logs
  (created automatically if missing). A `Record ID` column is added automatically if missing;
  existing data is not deleted.
- If you change the Apps Script code later, deploy a **new version** (Deploy → Manage deployments → Edit → New version), otherwise the old code keeps running.
- Never share the token. If it leaks, change `SITELOG_TOKEN` and update SiteLog settings.
