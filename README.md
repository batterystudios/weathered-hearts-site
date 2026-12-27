# The Weathered Hearts website

theweatheredhearts.com, a one-page site in plain HTML, hosted on Dreamhost. There is no build step.

- `site/` holds the whole site, exactly as uploaded. `site/index.html` is the page, with its styles and script inside.
- Every push to `main` uploads `site/` to Dreamhost (`.github/workflows/deploy.yml`). Anything in the web folder that isn't in `site/` is removed, so make changes here and not on the server.
- When an image or the audio changes, give the file a new name so browsers load the new one.
- The moving backgrounds are layers over the photos: the opening's rain, cloud and lamplight are drawn on one canvas (separate moving layers flickered in Firefox on Android). `mist.webp` repeats, and `lamplight.webp` lines up with `street-v2.webp`, so replace those two together. Everything stays still for visitors whose device asks for reduced motion, and "Pause motion" in the footer does the same.
- Around Benson, the tree, branches and grass (`branch-left.webp`, `branch-right.webp`, `grass.webp`) are cut from the Benson cover and mirrored in the page's styles. `benson-title.svg`, the heading, is traced from the cover's own lettering.
- Search and sharing details are at the top of `site/index.html`: title, description, share tags and structured data. `site/llms.txt` has the same facts in plain text for AI assistants. When a fact changes (release date, new song), change the page, the structured data and `llms.txt` together. `share-once-and-for-all-v2.jpg` is the 1200 by 630 share picture.
- The email signup posts to the Kit form 10388029, in Chris's Kit account. The form's look comes from `site/index.html`, and its emails and subscribers are managed in Kit.
- The upload logs in with the private key in the GitHub secret `DREAMHOST_SSH_KEY`. Its public half is in `~/.ssh/authorized_keys` for the Dreamhost user.

## Still to do
- Band social and streaming links.
- On release day, change "Spring 2027" (also in the search details, `llms.txt` and the share picture) and add the listening links.
