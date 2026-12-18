# Nathan Tewinpagti, portfolio site

One static page (`index.html`), no build step. Hosted on Vercel; every push to `main` redeploys it.

## Add a project
In `index.html`, copy the whole `<article class="project">` block under Projects and edit it.
For screenshots, upload images into `images/` and list them in the project's `shots` div:

```html
<img src="images/your-shot.jpg" alt="What it shows">
```

## Add your photo
Upload it as `images/photo.jpg`, then in the header replace `NT` with:

```html
<img src="images/photo.jpg" alt="Nathan Tewinpagti">
```
