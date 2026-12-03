# VettedHome homepage

Single-page static site (index.html). No build step.

## GitHub Pages deploy
1. GitHub par new repository banao (e.g. vettedhome-site), Public.
2. Is folder ki saari files upload karo (index.html, robots.txt, sitemap.xml, .nojekyll, README.md).
3. Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
4. 1-2 minute baad site live hogi: https://<username>.github.io/vettedhome-site/

## Custom domain (optional)
Settings > Pages > Custom domain mein domain daalo, aur DNS mein GitHub Pages ke records set karo.
Domain ke saath canonical, og:url, robots.txt aur sitemap.xml mein same domain use karo.
