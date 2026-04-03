# How to Deploy Thrifty Desk to GitHub Pages

## One-Time Setup (takes ~15 minutes)

### Step 1 — Create a GitHub Repository
1. Go to github.com and sign in
2. Click the **+** button → **New repository**
3. Name it: `thrifty-desk` (or any name you want)
4. Set it to **Public**
5. Click **Create repository**

### Step 2 — Upload the Website Files
1. In your new repo, click **Upload files**
2. Drag the entire contents of this `website/` folder into the upload area
   - index.html
   - style.css
   - about.html (if created)
   - blog/ folder (with all 3 posts)
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages
1. In your repo, go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Branch: **main** / Folder: **/ (root)**
4. Click **Save**
5. Wait ~2 minutes, then your site is live at:
   `https://YOUR-GITHUB-USERNAME.github.io/thrifty-desk/`

---

## Add Your Amazon Affiliate Links

### Step 1 — Sign Up for Amazon Associates
1. Go to: https://affiliate-program.amazon.com/
2. Sign up with your Amazon account
3. Your tracking ID will look like: `yourname-20`

### Step 2 — Replace the Placeholder Tag
Open each blog post file and do a **Find & Replace**:
- Find: `YOUR-TAG-20`
- Replace: `yourname-20` (your actual Associates ID)

Do this in all 3 blog post files:
- blog/best-budget-office-chairs.html
- blog/complete-budget-home-office-setup.html
- blog/best-budget-monitors-wfh.html

### Step 3 — Update the Files on GitHub
Re-upload the edited HTML files to your GitHub repo to replace the old ones.

---

## Custom Domain (Optional, ~$12/year)

If you want a real domain like `thriftydesk.com`:
1. Buy a domain at Namecheap or Google Domains (~$12/year)
2. In GitHub Pages settings, add your custom domain
3. Add a CNAME DNS record pointing to `YOUR-USERNAME.github.io`

---

## Weekly Content Updates

When new blog posts are ready, upload them to the `blog/` folder on GitHub
and add a new card to `index.html` linking to the new post.
