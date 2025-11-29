# Saurabh Pinjarkar · Digital Portfolio

A refreshed single-page portfolio built with semantic HTML and handcrafted CSS. It highlights academics at MIT Academy of Engineering, achievements in cybersecurity, hands-on circuits, and a growing technical skill set.

## Highlights

- Modern hero section with call-to-action buttons and live year footer
- Story-driven sections for About, Milestones, Projects, Skills, and Contact
- Responsive grid layout, custom gradients, and spotlight cards
- Uses the bundled `MY PHOTO.jpg` headshot with soft glow styling

## Getting started

```powershell
# from the repository root
Start-Process .\index.html
```

Any static server (such as `npx serve .`) will also work if you prefer running it locally in a browser with live reload.

## Customization tips

1. Update the hero statistics, achievements text, and skill chips directly in `index.html`.
2. Swap `MY PHOTO.jpg` with a new portrait while keeping the same filename (or adjust the `src` attribute).
3. Extend the Projects section with new cards to showcase additional builds or internships.

Enjoy showcasing your journey! 🚀

## Deploying to GitHub Pages

1. Create a new GitHub repository (for example `digital-portfolio`).
2. Copy all files from this folder into the repository and push:

	```powershell
	git init
	git add .
	git commit -m "Add portfolio"
	git branch -M main
	git remote add origin https://github.com/<username>/digital-portfolio.git
	git push -u origin main
	```

3. In the GitHub repository, open **Settings → Pages**, choose `Deploy from a branch`, pick the `main` branch and `/root` folder, then click **Save**.
4. GitHub builds the site automatically; within a minute or two it will be live at `https://<username>.github.io/digital-portfolio/`.

For custom domains, add your DNS `CNAME` record pointing to `username.github.io` and drop a `CNAME` file (containing your domain) in the project root before pushing.
