BALENNSTRONG MARKETPLACE — DARK DIGITAL STORE

Run locally:
1. Install Node.js (nodejs.org).
2. Extract this ZIP.
3. Open a terminal in this folder.
4. Run: npm install
5. Run: npm start
6. Visit: http://localhost:3000

Discord order webhook (optional):
Windows PowerShell, before npm start:
$env:DISCORD_WEBHOOK_URL="YOUR_DISCORD_WEBHOOK_URL"
npm start

Linux/macOS:
DISCORD_WEBHOOK_URL="YOUR_DISCORD_WEBHOOK_URL" npm start

This is a storefront/demo order-request flow. It does not take payment or automatically deliver products. Configure and test a Discord webhook securely on your server before publishing. Do not put webhook secrets in frontend files.
Products/prices/icons are sample data editable in public/app.js.
