# The Weathered Hearts website

theweatheredhearts.com, a one-page site in plain HTML, hosted on Dreamhost. There is no build step.

- `site/` holds the whole site, exactly as uploaded. `site/index.html` is the page, with its styles and script inside.
- Every push to `main` uploads `site/` to Dreamhost (`.github/workflows/deploy.yml`). Anything in the web folder that isn't in `site/` is removed, so make changes here and not on the server.
- When an image or the audio changes, give the file a new name so browsers load the new one.
- The upload logs in with the private key in the GitHub secret `DREAMHOST_SSH_KEY`. Its public half is in `~/.ssh/authorized_keys` for the Dreamhost user.

## Still to do
- Email signup: replace `KIT_FORM_ID` in `site/index.html` with the number from the Kit form's embed code, then send a test signup before this goes to `main`.
- Band social and streaming links.
- On release day, change "Spring 2027" and add the listening links.
