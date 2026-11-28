# Quality Education

A static website for the Quality Education project. It is built with plain HTML and CSS, with a small JavaScript handler on the contact page.

## Pages

- `index.html` — home page
- `about.html` — mission, approach, and team
- `services.html` — programme areas
- `faqs.html` — common questions
- `contact.html` — contact details and message form
- `style.css` — shared responsive styles
- `Images/` — images and the home page video

## Preview locally

From the project folder, start a small local web server:

```sh
python -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Contact form

This project has no server-side form handler. The contact form prepares an email in the visitor’s email app. For a production site, connect the form to a real, secure form service or backend.

## Publishing

The repository currently has no GitHub Pages site configured. To publish it with GitHub Pages, open the repository’s **Settings → Pages**, select the `main` branch and the root folder as the source, and save. The pages are linked with relative paths so they can be served from the repository’s project-site URL.
