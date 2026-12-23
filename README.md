# Minimi Locali

Hand-written static site. No build step, no dependencies, no JavaScript.

## Structure

```
index.html      Home: introduction, Writing list, link to tutorials, videos
tutorials.html  Tutorial series, with the list of parts
contact.html    Telegram and other links
blog/*.html     One file per post (imported from Substack, full text)
blog/img/       Original images, one folder per post
feed.xml        RSS feed (edit by hand)
style.css       All styling (colour and width tokens at the top)
logo-wide.png   Header logo; logo.svg is the tab icon
isolinee.svg    Contour lines behind the header
fonts/          Jost (titles and menu) and its licence
```

## Editing

- Open the `.html` files in a text editor. Every page shares the same
  `<header>` and `<footer>`: if you change the menu, change it everywhere.
- New post: copy an existing post in the same language, rename it after the
  title, update `<title>`, `<h1>`, the author, the date and the text. Then add
  a row to `index.html` (Writing) or `tutorials.html` (series), and an `<item>` to `feed.xml`.
- Menus and titles are in English. Posts in Italian get an `IT` tag in the list
  (copy an existing row) and `<html lang="it">` in their own page.
- The first post in the Writing list is shown large, with its subtitle in
  `<p class="desc">`. When you add a new one, move that line to it.
- New video: add a row to the "YouTube" list in `index.html`.
- Images: put them in `blog/img/<post-name>/` and reference them with `<img src="img/<post-name>/...">`.
  Add `class="paper"` to images with a white background: it dims them in the dark theme.

## Local preview

```
python3 -m http.server -d . 8000
```
Then open <http://localhost:8000>.

## Publishing (GitHub Pages)

Work happens on the `design` branch. The site is served from `main`, folder
`/ (root)`: merge `design` into `main` and push to publish.
On a free GitHub plan the repo must be public for Pages to work.

No Actions and no config file: it's already HTML, so Pages serves it as is.
The `.nojekyll` file stops Pages from running Jekyll over it.

Custom domain (optional): buy one anywhere (~10-12 EUR/year), add a `CNAME`
file containing the domain in the repo root, and set DNS as per the GitHub
Pages guide. Hosting stays free.
