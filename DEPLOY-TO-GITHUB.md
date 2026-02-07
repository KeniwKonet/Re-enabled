# Deploy RESS Website to GitHub Pages

## Quick Steps (5 minutes)

### 1. Create a new GitHub repository
- Go to [github.com/new](https://github.com/new)
- Name it: `ress-website` (or any name you like)
- Set to **Public** (required for free GitHub Pages)
- Click **Create repository**

### 2. Upload files
**Option A — Via GitHub Web UI (easiest):**
1. On the repository page, click **"uploading an existing file"**
2. Drag and drop **all files** from the extracted folder:
   - `index.html` (the website)
   - `logo-transparent.png`
   - `logo-dark.png`
   - `README.md`
3. Click **Commit changes**

**Option B — Via Terminal:**
```bash
# Extract the tar.gz
tar -xzf ress-github-deploy.tar.gz -C ress-website
cd ress-website

# Initialize git and push
git init
git add .
git commit -m "Initial commit: RESS website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ress-website.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under "Source", select **Deploy from a branch**
3. Branch: **main**, Folder: **/ (root)**
4. Click **Save**

### 4. Access your live site
Your site will be live at:
```
https://YOUR-USERNAME.github.io/ress-website/
```
It may take 1-2 minutes to deploy initially.

## Custom Domain (optional)
To use `www.reenabledsupport.com`:
1. In Settings → Pages → Custom domain, enter your domain
2. Add a CNAME record with your DNS provider pointing to `YOUR-USERNAME.github.io`
3. Enable "Enforce HTTPS"

## That's it! 🎉
