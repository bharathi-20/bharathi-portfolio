# Bharathi's Portfolio

🌐 **Live Portfolio:** [View My Portfolio](https://bharathi-portfolio-nu.vercel.app/)

Welcome to my personal developer portfolio!


A responsive, minimal-light personal portfolio built with plain HTML, CSS and JavaScript.

## Files
- `index.html` — page content and sections
- `styles.css` — layout, colors and responsive mobile styles
- `script.js` — mobile navigation and contact form behavior
- `assets/bharathi-profile.jpg` — profile photo

## Before deploying
1. Open `script.js`.
2. Find `const portfolioEmail = "YOUR_EMAIL_ADDRESS@example.com";`.
3. Replace the placeholder with the email address where you want to receive messages.
4. Save and test the form. It opens the visitor's default email app with their message pre-filled (it does not send silently or store messages on a server).

## Deploy to Vercel
### Option A — GitHub (recommended)
1. Create a new GitHub repository, for example `bharathi-portfolio`.
2. Upload the contents of this folder (make sure `index.html` is at the repository root).
3. Sign in to https://vercel.com and choose **Add New → Project**.
4. Import your `bharathi-portfolio` GitHub repository.
5. Vercel should detect a static site. Leave the framework preset as **Other**.
6. Leave Build Command and Output Directory empty, then click **Deploy**.
7. After deployment, Vercel gives you a live `.vercel.app` URL.

### Option B — Vercel CLI
Install Node.js, then run:
```bash
npm install -g vercel
cd bharathi-portfolio
vercel
```
Follow the prompts. For production deployment, run `vercel --prod`.

## Updating your site
Edit the HTML/CSS/JS files, commit and push to GitHub. Vercel automatically redeploys when the connected repository receives changes.

## Notes
- The project cards are text-only as requested; no project images are used.
- The contact form uses a `mailto:` flow. For a true website-hosted form that works without the visitor having an email app configured, connect a form service such as Formspree and use its endpoint.
- The portfolio does not include a resume download because a resume PDF was not provided.
