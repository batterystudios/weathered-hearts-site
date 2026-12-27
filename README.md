# The Weathered Hearts website

theweatheredhearts.com, a one-page site in plain HTML, hosted on Dreamhost. There is no build step.

- `site/` holds the whole site, exactly as uploaded. `site/index.html` is the page, with its styles and script inside.
- Every push to `main` uploads `site/` to Dreamhost (`.github/workflows/deploy.yml`). Anything in the web folder that isn't in `site/` is removed, so make changes here and not on the server.
- When an image or the audio changes, give the file a new name so browsers load the new one.
- The moving backgrounds are layers over the photos: `rain.webp` and `mist.webp` repeat, and `lamplight.webp` lines up with `street.webp`, so replace those two together. Everything stays still for visitors whose device asks for reduced motion, and "Pause motion" in the footer does the same.
- The email signup posts to the Kit form 10388029, in Chris's Kit account. The form's look comes from `site/index.html`, and its emails and subscribers are managed in Kit.
- The upload logs in with the private key in the GitHub secret `DREAMHOST_SSH_KEY`. Its public half is in `~/.ssh/authorized_keys` for the Dreamhost user.

## Still to do
- Band social and streaming links.
- On release day, change "Spring 2027" and add the listening links.
