# quailcreekrent.com

Static pages for quailcreekrent.com. Hostinger deploys this repo into `public_html` whenever `main` changes.

- `index.html`: home page with the general rental application
- `3301-nw-64th-st/`: listing page for 3301 NW 64th St, with the application's property address prefilled

The application form posts to `submit.php`, which lives only on the server, along with the `submissions/` folder. Both are listed in `.gitignore` so applicant data never ends up in GitHub.

Deploys automatically from GitHub (connected Dec 4, 2026).
