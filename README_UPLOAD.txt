Trishiv AR - Prepared upload folder
===============================

Files included (renamed to safe filenames):
- Brhamand-Pizza-20.usdz
- Trishiv-Platter-1.usdz
- Trishiv-Platter-2.usdz

Goal:
Upload this folder to a public GitHub repository named **trishiv-ar** under the GitHub account **MERAKIICUISINES-CODER** and enable GitHub Pages. After that, the USDZ files will be available at URLs like:

https://MERAKIICUISINES-CODER.github.io/trishiv-ar/Brhamand-Pizza-20.usdz

Steps (Web UI - easiest):
1. Log in to GitHub (https://github.com) with your account (MERAKIICUISINES-CODER).
2. Click the '+' icon -> New repository.
   - Repository name: trishiv-ar
   - Public: yes
   - Do not initialize with README (optional).
3. Create repository.
4. On the repo page click 'Add file' -> 'Upload files' and drag the contents of this folder (all files).
5. Commit changes.
6. Go to 'Settings' -> 'Pages' (or Settings -> Code and automation -> Pages)
   - Source: Deploy from a branch
   - Branch: main (or master)
   - Folder: / (root)
7. Click Save. Wait ~1 minute. Your site will be live at:
   https://MERAKIICUISINES-CODER.github.io/trishiv-ar/

Steps (CLI):
```bash
# replace <path-to-this-folder> with the folder path on your machine
cd <path-to-this-folder>
git init
git branch -M main
git remote add origin https://github.com/MERAKIICUISINES-CODER/trishiv-ar.git
git add .
git commit -m "Add USDZ AR files and index"
git push -u origin main
```

After deployment, test the AR links from an iPhone Safari using URLs like:
https://MERAKIICUISINES-CODER.github.io/trishiv-ar/Brhamand-Pizza-20.usdz

When the links work, send me the three final URLs and I will generate high-resolution QR codes and print-ready posters/stickers with embedded QR codes.
