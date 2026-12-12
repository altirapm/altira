ALTIRA APP - HOW TO PUT IT ONLINE (about 15 minutes, free)

Your data stays in your Google Sheet. This folder is only the app window (screen, icon, install support).
It talks to your Apps Script, exactly like the web address you use today.

STEP 1 - Update Apps Script (one time)
1. Paste the new Code.gs and Index.html into your Apps Script project.
2. Deploy > Manage deployments > pencil icon > Version: New version > Deploy.
3. Check the deployment settings: Execute as = Me, Who has access = Anyone.
   (The app needs "Anyone". Everything is still protected by your email + PIN sign-in.)
4. Copy the Web app address (it ends in /exec).

STEP 2 - Tell the app where Apps Script is
1. Open config.js in this folder with Notepad.
2. Replace PASTE_YOUR_APPS_SCRIPT_EXEC_URL_HERE with the address from step 1 (keep the quotes). Save.

STEP 3 - Put the folder on GitHub Pages (free)
1. Make a free account at github.com and click New repository. Name it altira. Choose Public. Create it.
2. Click "uploading an existing file". Drag in everything from this folder: index.html, config.js,
   manifest.webmanifest, sw.js and the icons folder. Click Commit changes.
3. Go to Settings > Pages. Under Branch choose main and / (root). Save.
4. After about a minute the app is live at https://YOURNAME.github.io/altira/

STEP 4 - Install it
- iPhone: open the address in Safari > Share button > Add to Home Screen.
- Android: open it in Chrome > menu > Install app.
- Computer: open it in Chrome or Edge > click the install icon at the right of the address bar.
It then opens in its own window with the Altira icon.

LATER
- To change the app: paste the new Index.html into Apps Script as usual, then ask for a new front end
  folder (index.html is built from it). Upload the new index.html to GitHub to replace the old one.
- Optional: in Apps Script > Project Settings > Script properties, add APP_URL = your new GitHub address,
  so owner emails link to the app instead of the old address.
- The old Apps Script address keeps working too.
