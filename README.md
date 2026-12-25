# 1. Creates README.md with your live GitHub Pages & AWS EC2 links and update commands
@"
# RADHA TRENDS & CO.

Fashion & apparel storefront for **Radha Trends & Co.**

## Live Links
- **GitHub Pages (HTTPS):** https://radhasolanki4143.github.io/radha-trends-co/
- **AWS EC2 (Apache2):** http://16.179.69.167 *(note: EC2 public IP may change if the instance is stopped/restarted)*

## Deployment Workflow
- **Local -> GitHub:**
  ```bash
  git add .
  git commit -m "Update site"
  git push origin main

  GitHub -> AWS EC2:

Bash
git -C /var/www/html pull origin main && systemctl reload apache2 

2. Adds canonical & link-preview (Open Graph) tags inside  of index.html (skips if already added)
$html = Get-Content index.html -Raw
$tags = @"



3. Stages, commits, and pushes both files to GitHub (auto-updates GitHub Pages)
git add README.md index.html
git commit -m "Add README with live links and canonical/OG tags"
git push origin main


### What this does
* **Step 1 (`README.md`):** Saves both of your live URLs and your update workflow right on your GitHub repository homepage.
* **Step 2 (`index.html`):** Adds SEO and link-preview tags so when you share the link on WhatsApp, Instagram, or LinkedIn, it displays your brand titnd description cleanly.
* **Step 3 (`git push`):** Uploads both changes to GitHub, which automatically updates `[https://radhasolanki4143.github.io/radha-trends-co/](https://radhasolanki4143.github.io/radha-trends-co/)`.

### Last 2 quick steps
1. **Sync AWS EC2:** Paste this into your EC2 Instance Connect terminal so your EC2 site pulls the same update:
   ```bash
   git -C /var/www/html pull origin main && systemctl reload apache2
Pin the link on GitHub: On [https://github.com/radhasolanki4143/radha-trends-co](https://github.com/radhasolanki4143/radha-trends-co), paste [https://radhasolanki4143.github.io/radha-trends-co/](https://radhasolanki4143.github.io/radha-trends-co/) into Websites.
