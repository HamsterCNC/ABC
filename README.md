# Aberdeen Beach Community website

The public website for Aberdeen Beach Community SCIO (Scottish charity SC055475).

- Live at: https://aberdeenbeachcommunity.co.uk (served by GitHub Pages from the `main` branch)
- Plain HTML and CSS. No build step: edit a page, commit, and the site updates in a minute or two.

## Pages
| File | Page |
|---|---|
| `index.html` | Home |
| `clubhouse.html` | Beach Club House |
| `get-involved.html` | Get Involved |
| `activities.html` | Beach Activities |
| `news.html` | News |
| `documents.html` | Documents (OSCR disclosure links) |

Styles are in `assets/style.css`; logos and photos are in `assets/`.

## Working on it
1. Make changes on a branch and open a pull request, so someone else can look before it goes live.
2. Merging into `main` publishes the change.
3. Preview locally with `python -m http.server 8765` in this folder, then open http://localhost:8765.

Keep the charity name and number SC055475 visible on every page (OSCR publicity duty).
`CNAME` holds the custom domain. Don't delete it.
