# Prometheus One — public website

Static pages for GitHub Pages: `index.html`, `privacy.html`, `security.html`. No application code here.

Before publishing, replace every `CONTACT_EMAIL` with a real contact address:

    sed -i 's/CONTACT_EMAIL/you@example.com/g' *.html && ! grep -l CONTACT_EMAIL *.html
