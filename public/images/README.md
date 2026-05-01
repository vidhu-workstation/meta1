# Image Drop Zone — Meta Minds

Replace the gradient placeholders by dropping the right files at these paths.
Filenames must match (or update the references in the components).

## Hero — 3-column angled carousel

`/public/images/hero/`
- `col1-a.jpg`, `col1-b.jpg`, `col1-c.jpg` — left column carousel (e.g. on-stage shots)
- `col2-a.jpg`, `col2-b.jpg`, `col2-c.jpg` — middle column carousel (e.g. coaching / portrait)
- `col3-a.jpg`, `col3-b.jpg`, `col3-c.jpg` — right column carousel (e.g. recognition / awards)

Recommended: tall portrait crops, 1200×1800px, JPG, dark/moody preferred for legibility.

## Client logos marquee

`/public/images/clients/`
- One PNG per client, ideally 200×80 transparent. Then update
  `src/components/ClientMarquee.astro` to add `img: "/images/clients/foo.png"`
  on each client.

## Gallery

`/public/images/gallery/g1.jpg` through `g9.jpg` — 4:3 crops, 1200×900 ideal.

## Blog

`/public/images/blog/p1.jpg` through `p6.jpg` — 16:10 crops, 1200×750.

## Anoop portrait (about page)

`/public/images/anoop-portrait.jpg` — 4:5 portrait crop, 1000×1250.

---

Until images are added, every section gracefully falls back to navy / gold
gradients so the site still looks polished during build-out.
