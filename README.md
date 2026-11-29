# Sammy Consult RX — HTML-Only Website

## Project Description
A six-page, HTML-only small business website built to demonstrate complete mastery of semantic HTML5, multi-page relative navigation, accessible data tables, accessible forms, and W3C standards validation without CSS or JavaScript.

## Pages Included
- `index.html` — Homepage with site overview, figure/figcaption, decorative divider, and ordered workflow steps.
- `about.html` — Company mission, external WCAG reference link, and a semantic description list (`<dl>`).
- `services.html` — Service comparison using a structured data `<table>` with `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, and `scope` attributes.
- `blog.html` — Multiple `<article>` posts paired with an `<aside>` of recommended external resources.
- `contact.html` — Contact details using `<address>`, a `mailto:` link, and a child-folder link to the application page.
- `pages/application.html` — Client project application form inside a subfolder, demonstrating parent-folder (`../`) navigation and native form controls.

## HTML Features Used
- Document metadata (`<!doctype html>`, `lang="en"`, `charset="utf-8"`, `viewport`, `description`, `<title>`).
- Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<address>`).
- Text and list semantics (`<strong>`, `<em>`, `<time>`, `<ul>`, `<ol>`, `<dl>`, `<dt>`, `<dd>`).
- Links: same-folder relative, child-folder (`pages/application.html`), parent-folder (`../index.html`), fragment (`#process`), external HTTPS, and `mailto:`.
- Accessible images (`alt` text, empty `alt=""` for decorative divider, `<figure>`, `<figcaption>`, explicit `width` and `height`).
- Semantic data table with `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, `<th>` with `scope`, and `colspan`.
- Accessible form with `text`, `email`, `tel`, `select`, `radio`, `checkbox`, `textarea`, explicit `<label for="...">`, `<fieldset>`, `<legend>`, validation constraints, and `<button type="submit">`.

## What I Learned
- How to structure a multi-page site so navigation works reliably across root and nested folders.
- Why native HTML elements (like `<button>`, `<label>`, and `<th>` with `scope`) provide essential keyboard and screen-reader accessibility automatically.
- How to use the W3C Nu HTML Checker to verify document validity rather than relying only on browser rendering.

## Challenges Encountered
- Keeping relative paths consistent when linking into `pages/application.html` and back out using `../`.
- Ensuring every form input had a unique `id` matched to an explicit `<label>` and properly grouped inside `<fieldset>` and `<legend>`.

## Resources and Media Licences / Attributions
- All SVG graphics (`images/studio-workspace.svg` and `images/divider.svg`) were created originally for this project (CC0 / Public Domain).
- Reference documentation: [MDN Web Docs — HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) and [W3C Nu HTML Checker](https://validator.w3.org/nu/).