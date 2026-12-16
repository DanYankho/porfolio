PORTFOLIO — how to edit your site
=================================

Content lives in two places:

  data/projects.json   projects: title, description, links, tags, categories
  data/skills.json     "What I work with": categories, skill names and notes
  data/contact.json    contact headline, blurb, email, social links
  index.html           hero text, About, and Experience/Education
                       (search for the section comments, e.g. "ABOUT")

Each JSON file starts with a "_readme" key that documents every field. The
site ignores unknown keys, so you can leave yourself notes inside the JSON.
When adding entries, keep valid JSON: double quotes, no trailing commas.

Quick recipes
------------
Add a project    -> append an object to the "projects" array in
                    data/projects.json. Filter chips are built automatically
                    from the "categories" values you use.
Feature a project-> add "featured": true to make its card span two columns.
Remove a project -> delete its object from the array.
Add a skill      -> append { "name": "...", "note": "..." } to a category.
Change email     -> edit "email" in data/contact.json (empty string hides it).
Add a social     -> append { "icon": "github", "label": "GitHub",
                             "url": "https://..." } to "socials".
                    Icons available: github, linkedin, mail, link.

Preview locally
---------------
Browsers block JSON loading when index.html is opened directly from disk
(file://), so serve the folder over HTTP instead. From inside this folder run:

    python3 -m http.server 8000

then open http://localhost:8000 in your browser.

Hosting
-------
Upload the whole folder (index.html + data/) to any static host — GitHub
Pages, Netlify, Vercel, Cloudflare Pages. There is no build step.
Fonts (Playfair Display, DM Sans) load from Google Fonts; the page falls back
to Georgia and system fonts if they are unavailable.


Images (put these in an "assets" folder next to index.html)
-----------------------------------------------------------
  assets/danford.jpg        your hero portrait (portrait orientation, about
                            4:5, e.g. 1200 x 1500). If it is missing, the hero
                            shows your initials instead.
  assets/thumbs/*.png/jpg   one thumbnail per project tile; the paths are set
                            in data/projects.json ("thumbnail"). A missing
                            image falls back to a coloured placeholder.
  Tip: avoid spaces and "&" in file names (e.g. rename "Untitled design.gif"
  to "magic-wall.gif" and update projects.json).

Work grid behaviour
-------------------
  Mouse: hover darkens the tile and shows the description; click anywhere on
  the tile to open the project.
  Touch (phone/tablet): first tap darkens the tile and shows the description
  with an "Open project" button; tap the button to open. Tap the tile again
  (or another tile) to close it.
  Tile shapes: set "size" to normal, wide, tall or large in projects.json.
