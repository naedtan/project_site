# Nathan Tewinpagti, portfolio site

One static page (`index.html`), no build step. Hosted on Vercel; every push to `main` redeploys it.

## Add a project
In `index.html`, copy the whole `<article class="project">` block under Projects and edit it.
Upload screenshots into `images/`, then list each one inside the project's `shots` div:

```html
<figure>
  <a href="images/your-shot.webp"><img src="images/your-shot.webp" alt="What it shows" loading="lazy"></a>
  <figcaption>Short caption</figcaption>
</figure>
```
