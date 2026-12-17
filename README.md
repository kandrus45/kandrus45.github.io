# Kade Andrus – IS 201 Final Web Development Project (Clean Blog build)

The professional side uses the Start Bootstrap **Clean Blog** theme (v6.0.9, MIT license).
I kept the theme's structure and edited the content.

| Page | File | What it is |
|---|---|---|
| Home | `index.html` | Clean Blog home page. The masthead shows "Kade Andrus", and the preview cards link to the About & Résumé page, the IS 201 post, the running page, and the sauna app. |
| About & Résumé | `about.html` | A short About Me plus my full HTML résumé |
| IS 201 post | `post.html` | "What I learned building this site in IS 201" |
| From-scratch page (running) | `html/scratch.html` | Written from a blank HTML file with no Bootstrap; uses `css/scratch.css` (Custom CSS 2); has the YouTube video and Tableau viz |
| Web app | `html/app.html` | Sauna Session Planner (HTML, CSS, and JavaScript in one file), built with AI help |

`css/custom.css` is **Custom CSS 1**. It is linked after the theme's `css/styles.css` on the three theme pages and adds a few blue, black, and white touches.

## Folders

```
index.html  about.html  post.html  README.md  LICENSE-startbootstrap-clean-blog.txt
assets/   favicon.ico, img/ (theme masthead images)
css/      styles.css (theme), custom.css (Custom CSS 1), scratch.css (Custom CSS 2)
js/       scripts.js (theme)
images/   running-sunrise.svg, favicon.ico (running page and app)
html/     scratch.html, app.html
```

`assets/img/contact-bg.jpg` is part of the original theme. The contact page was removed because its form needs a Start Bootstrap Forms token, so nothing on the site uses that image.

All links are relative and match the file-name case, so the site works the same in Live Server and on GitHub Pages.

## Preview in VS Code (Live Server)

1. Open this folder in VS Code (`File > Open Folder...`).
2. Install the **Live Server** extension if you don't have it.
3. Right-click `index.html` and choose **Open with Live Server**.

## Publish on GitHub Pages (repo kandrus45.github.io)

1. On GitHub, create a new **public** repository named `kandrus45.github.io`.
2. In VS Code, open Source Control, initialize the repository, commit all the files in this folder, and push to `kandrus45.github.io`.
3. On GitHub, go to **Settings > Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and click **Save**.
4. After a minute or two the site is live:
   - Home: https://kandrus45.github.io/
   - About & Résumé: https://kandrus45.github.io/about.html
   - From-scratch page: https://kandrus45.github.io/html/scratch.html
   - Web app: https://kandrus45.github.io/html/app.html

## Credits

- Theme: Start Bootstrap "Clean Blog" v6.0.9, MIT License (see `LICENSE-startbootstrap-clean-blog.txt`). Fonts and Font Awesome load from the theme's CDN links.
- Running illustration: original SVG made for this project.
- Tableau dashboard: "From London to New York, in 500 miles" by Andy Kriebel on Tableau Public.
- Video: "What Is Perfect Running Form?" by Global Triathlon Network on YouTube.
