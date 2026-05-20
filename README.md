
# MS Dhoni Static Website

A responsive static website dedicated to MS Dhoni.

## Files Included
- index.html
- styles.css
- script.js

## How To Run Locally

### Option 1
Open `index.html` directly in browser.

### Option 2 (Apache/httpd)

Copy the files into:

- `/var/www/html/`

Then restart Apache:

```bash
sudo systemctl restart httpd
```

Access:

```bash
http://YOUR_SERVER_IP
```

## GitHub Push Commands

```bash
git init
git add .
git commit -m "MSD static website"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

## Clone On Server

```bash
git clone YOUR_GITHUB_REPO_URL
cd REPO_NAME
sudo cp -r * /var/www/html/
sudo systemctl restart httpd
```
