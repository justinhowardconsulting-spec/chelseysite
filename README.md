[README.txt](https://github.com/user-attachments/files/22665338/README.txt)
Chelsey Evelyn Photography — Netlify CMS Setup
=============================================

Files included:
- index.html
- /admin/index.html
- /admin/config.yml
- /data/site.json
- /images/hero.jpg (your lakeside maternity)
- /images/portfolio-1.jpg … portfolio-4.jpg (your sample images)

Quick Start on Netlify
----------------------
1) Zip these files and drag–drop to Netlify (or push to your connected repo).
2) In Netlify Dashboard:
   - Go to **Site settings → Identity → Enable Identity**.
   - Under Identity → **Registration**: choose *Invite only*.
   - Click **Invite users** and send an invite to your own email.
   - Under **Identity → Services**, enable **Git Gateway**.
3) Visit **/admin** on your site (e.g., yoursite.netlify.app/admin), log in, and edit content.
4) Upload images via the CMS (they will go to `/images/uploads`). Update the `site.json` content there.

Payments
--------
Paste your Stripe Payment Links and PayPal.me handle in the CMS under **Payments**.

Images
------
Add an About photo at `/images/chelsey.jpg` or via the CMS, and optionally `/images/og-cover.jpg` for social sharing.
