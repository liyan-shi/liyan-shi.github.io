# liyanshi.com

Source for <https://www.liyanshi.com>, a single static page hosted on GitHub Pages.
No build step: what is in this folder is what is served.

## Layout

| Path | What it is |
|---|---|
| `index.html` | The page. All text and links live here. |
| `style.css` | Fonts, spacing, mobile layout. |
| `files/` | Papers, appendices, slides, CV, dataset. Served at `www.liyanshi.com/files/<filename>`. |
| `images/` | The profile photo. |
| `fonts/` | Self-hosted open-licence fonts (licences in `fonts/OFL-*.txt`). |
| `CNAME` | Tells GitHub Pages the site's domain. Don't delete. |
| `home-pursuit/` | Redirect from the old Squarespace page address. |

## Common edits

**Replace the CV or a paper with a new version:** overwrite the file in `files/` using the *same filename*
(for example `files/CV_LiyanShi.pdf`). Nothing else changes. Other sites link to these addresses, so keep
filenames stable; add a new file rather than renaming an old one.

**Add a paper:** put the PDF in `files/`, then copy one `<article class="paper"> ... </article>` block in
`index.html` into the right section and edit the title, links, co-authors and journal line.

**Change the styling:** edit `style.css`, then change the `?v=...` value on the stylesheet link in
`index.html` and `404.html` to any new value. Browsers keep a stylesheet for ten minutes; the new
value makes them fetch the changed one at once.

**Move a working paper to Publications:** cut its `<article>` block and paste it under the
Publications heading; add the journal line (`<p class="venue">`) and link the title to the journal page.

## Preview and publish

Preview locally:

    python3 -m http.server 8765

then open <http://localhost:8765>.

Publish: commit and push to the `main` branch. GitHub Pages updates the live site in about a minute.
