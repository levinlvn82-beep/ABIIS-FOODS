# Abi’s Foods — Taste Like Home

Website for the Abi’s Foods cloud kitchen: daily meals, subscriptions, corporate food and functions.
Plain HTML, CSS and JavaScript. There is nothing to install or build.

## Files
| File | What it is |
|---|---|
| `index.html` | Page structure and text |
| `style.css` | All design: colours, layout, animation, phone/tablet/desktop sizes |
| `script.js` | Intro, 3D photo wall, flip cards, gallery, WhatsApp/call buttons, Admin panel |
| `assets/` | All photos, the logo emblem and the background (`bg.jpg`) |
| `package.json` | Optional: lets you run `npm start` for a local preview |

## Run locally
Double-click `index.html`, or run `npm start` (needs Node.js) and open the address it shows.

## Change things
- **Phone / WhatsApp / email:** in `script.js`, edit `DEFC` (search for `DEFC`). The number is 10 digits for the phone and `91` + number for WhatsApp.
- **Menu items and photos:** in `script.js`, edit the `D0` list (name, description, category, photo key). Put new photos in `assets/` and add the file to the `IMG` list at the top of `script.js`.
- **Quick edits without code:** open the site, click **Admin** in the footer (default passcode `abis2026`), add photos, rename or remove items, change contact details. Admin edits save only in that browser. Use Export/Import to move them.
- **Colours:** top of `style.css` (`:root`).
- No prices are shown anywhere by design; customers call or WhatsApp.

## Deploy: GitHub → Vercel → your .com (all free)

This is a plain static site. Vercel needs no build step.

### 1. Put the files on GitHub
1. Create a free account at github.com and click **New repository**. Name it `abis-foods`, keep it **Private** or Public, and click **Create repository**.
2. On the new repository page click **uploading an existing file**.
3. Unzip `abis-foods-project.zip`, open the `abis-foods` folder, select **everything inside it** (`index.html`, `style.css`, `script.js`, `README.md`, `package.json`, `vercel.json`, `.gitignore` and the `assets` folder) and drag it into the browser.
   `index.html` must sit at the top level of the repository, not inside another folder.
4. Click **Commit changes**.

(Using the command line instead: `git init`, `git add .`, `git commit -m "Abi's Foods website"`, `git branch -M main`, `git remote add origin <your repo url>`, `git push -u origin main`.)

### 2. Deploy on Vercel
1. Go to vercel.com and sign up with **Continue with GitHub**.
2. Click **Add New → Project**, find `abis-foods` and click **Import**.
3. Framework Preset: **Other**. Leave Build Command, Output Directory and Install Command empty.
4. Click **Deploy**. In about a minute you get a live link like `abis-foods.vercel.app`.

Every time you change a file on GitHub, Vercel republishes the site automatically.

### 3. Connect your .com
1. In Vercel open the project → **Settings → Domains** → type your domain (for example `abisfoods.com`) → **Add**. Also add `www.yourdomain.com` and choose to redirect it to the main one.
2. Vercel shows the DNS records it needs. Typically:
   - Type **A**, name `@`, value `76.76.21.21`
   - Type **CNAME**, name `www`, value `cname.vercel-dns.com`
   Always use the values Vercel shows you if they differ.
3. Log in where you bought the domain, open **DNS settings**, and add those records (delete any old A or CNAME record for the same name first).
4. Wait a few minutes to a few hours. Vercel turns the status green and adds the HTTPS lock automatically.

### Updating photos later
Replace the file inside `assets/` (keep the same file name) or add a new file and list it at the top of `script.js`, then commit on GitHub. Photos added through the in-page Admin panel only save in that one browser, so for changes everyone should see, update the files on GitHub.

Contact: 7010933369 · abisfoods99@gmail.com
