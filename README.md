# jakeschaner.com

Jake Schaner's personal site: outdoor photography (**Sights**), writing (**Thoughts**), and **About**.

It's a *static site*: a handful of plain files with no database and no WordPress. Cloudflare Pages
serves them for free, and every change saved to this GitHub repo goes live within about a minute.

## What's in here

| File / folder | What it is |
|---|---|
| `index.html` | The whole site: layout, colors, photos list, quotes, About text |
| `posts.json` | The list of blog posts (title, date, short excerpt, cover photo) |
| `posts/` | One file per post with the full text, written in Markdown |
| `js/marked.min.js` | A small open-source helper that turns the Markdown in `posts/` into formatted text (don't edit) |
| `favicon.svg` | The little icon in the browser tab |
| `robots.txt` | Asks AI-training crawlers to stay out (search engines are still welcome) |
| `_headers` | Extra settings Cloudflare adds to every page (anti-AI-scraping tag, caching) |

## Add a blog post

1. In the `posts/` folder, add a new file named after the post, all lowercase with dashes, e.g.
   `posts/boundary-waters-2026.md`. Write the post in plain text:
   - Leave a blank line between paragraphs.
   - `## Heading` makes a section heading.
   - `> text` makes a pull quote.
   - `![description](https://link-to-photo.jpg)` adds a photo.
2. Open `posts.json` and add an entry at the top, using the same name (without `.md`) as the `slug`:
   ```json
   {
     "slug": "boundary-waters-2026",
     "title": "Boundary Waters, 2026",
     "date": "2026-12-01",
     "excerpt": "One or two sentences that show on the Thoughts page...",
     "image": "https://link-to-cover-photo.jpg",
     "draft": false
   },
   ```
   Every entry except the last one needs a comma after its closing `}`.
   Set `"draft": true` to hide a post until it's ready.
3. Save (commit) the changes in GitHub. The post is live about a minute later at
   `jakeschaner.com/#thoughts/boundary-waters-2026`.

The two posts in there now are **samples**. Delete them (both the `.md` file and the entry in `posts.json`)
once you've added real ones.

## Swap in your own photos

In `index.html`, find `var photos = [` near the bottom. Each line is one photo (title, location, date,
image link). The same list feeds both the scrolling homepage panel and the Sights gallery.

The easiest place to keep photos: make an `images/` folder in this repo, upload them there, and use
`/images/your-photo.jpg` as the image link. Keep each photo under ~1 MB (export at about 2000 px wide)
so the site stays fast.

## Still to do

- [ ] Replace the sample photos (they're stock photos from Unsplash)
- [ ] Replace the sample blog posts
- [ ] Put a real email address in the About section (search `index.html` for `jake@example.com`)
- [ ] Swap `favicon.svg` for the circular logo once it's ready

## How it's hosted

- **Code:** this GitHub repo
- **Hosting:** Cloudflare Pages, connected to this repo, set to **no build command** and
  **output directory `/`**. It serves the files exactly as they are.
- **Domain:** jakeschaner.com, with its DNS (the internet's address book for the domain) managed in Cloudflare
