# 💻 Complete VSCode Guide - GitHub Pages Deployment

## 📋 Prerequisites
- VSCode installed ([Download here](https://code.visualstudio.com/))
- Git installed ([Download here](https://git-scm.com/downloads))
- GitHub account ([Sign up here](https://github.com))

---

## 🚀 Step-by-Step Guide

### **PART 1: Set Up Your Project in VSCode**

#### Step 1: Create Project Folder
1. Open **File Explorer** (Windows) or **Finder** (Mac)
2. Create a new folder called `valentine-lakshita`
3. Inside this folder, create another folder called `images`

Your structure should look like:
```
valentine-lakshita/
└── images/
```

#### Step 2: Open Folder in VSCode
1. Open **VSCode**
2. Click **File** → **Open Folder**
3. Select the `valentine-lakshita` folder
4. Click **Select Folder** (or **Open** on Mac)

#### Step 3: Add Your Files
1. **Download the HTML file** I just created (named `index.html`)
2. **Drag and drop** `index.html` into the VSCode window (into the root of valentine-lakshita folder)
3. **Add your photos** to the `images` folder:
   - Rename them to: `photo1.jpg`, `photo2.jpg`, `photo3.jpg`, etc.
   - Or use any names you like (you'll update the code)
4. **Add your celebration GIF**:
   - Drag your GIF into the root folder (same level as index.html)
   - Rename it to `celebration.gif`

Your folder should now look like:
```
valentine-lakshita/
├── index.html
├── celebration.gif
└── images/
    ├── photo1.jpg
    ├── photo2.jpg
    ├── photo3.jpg
    └── ... (more photos)
```

#### Step 4: Update the Configuration
1. In VSCode, open `index.html`
2. Find this section (around line 217):
```javascript
const GITHUB_PHOTOS = [
    'photo1.jpg',
    'photo2.jpg',
    'photo3.jpg',
    // ...
];
```
3. **Update with YOUR actual photo filenames**
4. Example:
```javascript
const GITHUB_PHOTOS = [
    'our-first-date.jpg',
    'beach-day.jpg',
    'birthday-2024.jpg',
    'concert.jpg',
    'hiking.jpg',
];
```
5. **Save the file** (Ctrl+S or Cmd+S)

---

### **PART 2: Test Locally (Optional but Recommended)**

#### Step 5: Install Live Server Extension
1. In VSCode, click the **Extensions** icon (left sidebar, looks like 4 squares)
2. Search for **"Live Server"**
3. Click **Install** on "Live Server" by Ritwick Dey
4. Wait for installation to complete

#### Step 6: Preview Your Site
1. Right-click on `index.html` in VSCode
2. Select **"Open with Live Server"**
3. Your site will open in your default browser!
4. Test it:
   - Do the photos load?
   - Does the GIF play when you click "YES"?
   - Does the "No" button work?

If anything doesn't work, go back and check your file paths!

---

### **PART 3: Initialize Git Repository**

#### Step 7: Open Terminal in VSCode
1. In VSCode, click **Terminal** → **New Terminal** (or press Ctrl+` or Cmd+`)
2. You should see a terminal at the bottom of VSCode
3. Make sure it shows your project path: `valentine-lakshita`

#### Step 8: Initialize Git
Type these commands **one at a time**, pressing Enter after each:

```bash
git init
```
*This creates a new Git repository*

```bash
git add .
```
*This stages all your files*

```bash
git commit -m "Initial commit - Valentine's proposal for Lakshita"
```
*This commits your files*

You should see output like:
```
[main (root-commit) abc1234] Initial commit - Valentine's proposal for Lakshita
 13 files changed, 500 insertions(+)
```

---

### **PART 4: Create GitHub Repository**

#### Step 9: Create Repository on GitHub
1. Go to [github.com](https://github.com) and sign in
2. Click the **"+"** icon (top right) → **"New repository"**
3. Repository name: `valentine-lakshita`
4. Description: `Valentine's Day proposal for Lakshita 💖`
5. **Make it Public** (required for free GitHub Pages)
6. **DO NOT** check "Add a README file"
7. Click **"Create repository"**

#### Step 10: Copy Repository URL
After creating the repo, you'll see a page with setup instructions.

Copy the repository URL. It looks like:
```
https://github.com/YOUR-USERNAME/valentine-lakshita.git
```
(Replace YOUR-USERNAME with your actual GitHub username)

---

### **PART 5: Connect VSCode to GitHub**

#### Step 11: Link Your Local Repo to GitHub
Back in the VSCode terminal, type:

```bash
git remote add origin https://github.com/YOUR-USERNAME/valentine-lakshita.git
```
*Replace YOUR-USERNAME with your GitHub username!*

Then:
```bash
git branch -M main
```

Then:
```bash
git push -u origin main
```

#### Step 12: Authenticate (First Time Only)
When you push for the first time, you'll be asked to authenticate:

**Option A: Using Browser**
- A browser window will open
- Click "Authorize" or sign in to GitHub
- VSCode will be authorized

**Option B: Using Personal Access Token**
If prompted for username/password:
1. Username: Your GitHub username
2. Password: **NOT your GitHub password!**
   - Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Click "Generate new token (classic)"
   - Give it a name like "VSCode"
   - Check "repo" scope
   - Click "Generate token"
   - Copy the token (you won't see it again!)
   - Paste it as the password in VSCode

After successful authentication, you'll see:
```
Enumerating objects: 15, done.
...
To https://github.com/YOUR-USERNAME/valentine-lakshita.git
 * [new branch]      main -> main
```

#### Step 13: Verify Upload
1. Go to your repository on GitHub: `https://github.com/YOUR-USERNAME/valentine-lakshita`
2. You should see all your files:
   - index.html
   - celebration.gif
   - images folder with all photos

---

### **PART 6: Enable GitHub Pages**

#### Step 14: Turn On GitHub Pages
1. In your GitHub repository, click **Settings** (top menu)
2. Scroll down the left sidebar, click **Pages**
3. Under **Source**, select:
   - Branch: **main**
   - Folder: **/ (root)**
4. Click **Save**
5. Wait 1-2 minutes

#### Step 15: Get Your Live URL
1. Refresh the GitHub Pages settings page
2. You'll see a message:
   ```
   Your site is live at https://YOUR-USERNAME.github.io/valentine-lakshita/
   ```
3. Click the link to visit your site!
4. **Copy this URL** - this is what you'll share with Lakshita! 💖

---

### **PART 7: Making Updates (Future Changes)**

#### If You Want to Add More Photos Later:

1. Add new photos to the `images` folder in VSCode
2. Update the `GITHUB_PHOTOS` array in `index.html`:
```javascript
const GITHUB_PHOTOS = [
    'photo1.jpg',
    'photo2.jpg',
    'new-photo.jpg',  // ← Add this
];
```
3. Save the file
4. In VSCode terminal, run:
```bash
git add .
git commit -m "Added new photos"
git push
```
5. Wait 1-2 minutes, then refresh your site!

---

## 🎯 Quick Reference - Terminal Commands

### Initial Setup (Do Once)
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR-USERNAME/valentine-lakshita.git
git branch -M main
git push -u origin main
```

### Making Changes (Do Every Time You Update)
```bash
git add .
git commit -m "Description of changes"
git push
```

---

## ✅ Final Checklist

Before sharing with Lakshita:

- [ ] All photos are in the `images` folder
- [ ] Photos are named correctly (photo1.jpg, photo2.jpg, etc.)
- [ ] `GITHUB_PHOTOS` array is updated with all filenames
- [ ] `celebration.gif` is in the root folder
- [ ] Tested locally with Live Server (optional)
- [ ] All files committed to Git
- [ ] Pushed to GitHub successfully
- [ ] GitHub Pages is enabled
- [ ] Site loads at `https://YOUR-USERNAME.github.io/valentine-lakshita/`
- [ ] All photos display correctly
- [ ] Celebration GIF plays when clicking "YES"

---

## 🆘 Troubleshooting

### "git: command not found"
**Solution:** Git is not installed.
- Download from: https://git-scm.com/downloads
- Install it
- Restart VSCode
- Try again

### Photos Not Showing on GitHub Pages
**Check:**
1. ✅ Files are actually in the `images` folder on GitHub
2. ✅ Filenames match EXACTLY (case-sensitive!)
   - `Photo1.jpg` ≠ `photo1.jpg`
3. ✅ Files are JPG or PNG format
4. ✅ Wait 2-3 minutes after pushing changes

**Test individual photo URLs:**
```
https://YOUR-USERNAME.github.io/valentine-lakshita/images/photo1.jpg
```

### GIF Not Playing
**Check:**
1. ✅ File is actually a `.gif` file
2. ✅ Named exactly `celebration.gif`
3. ✅ In the root folder (not in images folder)

**Test GIF URL:**
```
https://YOUR-USERNAME.github.io/valentine-lakshita/celebration.gif
```

### "Permission denied" When Pushing
**Solution:** Authentication issue
1. Try pushing again: `git push`
2. If using token, make sure it has "repo" permissions
3. Token might have expired - generate a new one

### Changes Not Showing on GitHub Pages
**Solution:**
1. Check if changes are on GitHub: `https://github.com/YOUR-USERNAME/valentine-lakshita`
2. GitHub Pages can take 1-5 minutes to update
3. Try hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
4. Try incognito/private browsing mode

---

## 🎉 You're Done!

Your Valentine's proposal is now live on the internet! 

**Share this URL with Lakshita:**
```
https://YOUR-USERNAME.github.io/valentine-lakshita/
```

Made with 💖 in VSCode
