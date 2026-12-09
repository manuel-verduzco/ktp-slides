# Simple is better: project context

This file is loaded at the start of every session. Read `README.md` next: it lists every slide and the keys.

## What this is

The HTML slide deck for the talk "Simple is better": presenting results to the people who decide, when part of the audience is not technical. Files: `index.html`, `style.css`, `deck.js`. Dependency-free, 1920x1080 stage, steps via `data-steps` and `.step-N`, CSS-only animations. Live at https://manuel-verduzco.github.io/ktp-slides/ (builds from `main`).

## First step in every session

Cloud sessions can start from an old copy of this repo. Before any work, run `git fetch origin` and base your branch on `origin/main` (for example `git checkout -B draft origin/main`). Check that `git log --oneline -3` shows the latest commit and that `CLAUDE.md` and slides 1 to 15 are in the working folder.

## Where it stands

- Slides 1 to 10 are built. Slide 2 is "About me": a no-text picture collage (family, Mexico flag, cooking, own photos, career pictures with small logo badges), no clicks: every picture glides in together as one batch. The photos are the user's own except the biomedical and data science ones (look like stock). The repo is public, so these photos are public once pushed.
- Slide 11 is the intro for the third habit (slide-8 layout: red "Wait to be asked" questions, click, green "Say it first" answers; example wording only). Slide 12 is the example: "Say what you would do next." The user's LMC07 "Future action" slide in the slide-4 frame (two images in `assets/img`: full, and main points only); one click wipes the sub-points in from the top. The user approved using this slide image; it has no names, money, CSIS or MELCOM.
- Slides 13 to 15 are the closing set: practise at LMC meetings, same person two years apart, "Next meeting, don't overcomplicate it." then "Simple is better." (same size). Slide 15 has two steps: the text first, then one click slides it left and shows the LinkedIn QR code (`assets/img/linkedin-qr.png`) with "Scan to connect on LinkedIn" (no name, on purpose).
- A small slide number (just the number) sits bottom right, hidden on slides 1 and 15. `favicon.svg` is the three-colour strip.
- `README.md` lists every slide, the keys, and a To do section.

## Style to keep

- DM Sans, speech-bubble shapes.
- Red means problem or technical. Green means plain or good.
- Centred layouts with 90 to 120 px side margins.
- Plain, non-jargon wording: the audience is not all technical. British spelling.
- Talk themes: ownership of the project, the expert does not need fancy words, lead with results and keep the detail as backup slides or in executive summaries.

## How to work with the user

- Brainstorm each next slide and wait for their pick before building it. They often change direction.
- Work on the branch the session gives you (for example `claude/...`) or on `draft`. Never work on `main`, and never push to `main` or merge without the user's explicit OK. They check changes before anything goes live.
- Keep it simple: fewer boxes, fewer words, bigger text.

## Not in this repo

- The user's original LMC PDFs (they contain figures and names). All 219 slides are exported as images in a separate **private** repo, `manuel-verduzco/ktp-slide-bank`: start with its `INDEX.md` and contact sheets. If the session cannot attach it, ask the user to upload the slide image instead. Never copy an image from the bank into this public repo without masking names, the CSIS tool name, the MELCOM logo and money values.
- Older handoff notes (`HANDOFF.md`, `handoff.zip`) may sit in a local folder; they are not tracked.

## If a push fails

An earlier cloud session got a GitHub 403 (`repo_not_connected`). The Claude GitHub app needs to be installed for `manuel-verduzco/ktp-slides` with write access. Tell the user rather than working around it.

## Open decisions

- **Slide 10 has blurred numbers.** The LMC07 "Impact of the project" slide has the CSIS tool name, the MELCOM logo and the three figures (lines processed, labour hours, salaries) blurred. The 5 and 30,000 items/hour, 30% and 9,600 workers figures stay visible.

## Decisions that look odd but are on purpose

- **Slide 8 holds back two answers.** NSN and NCAGE (acronyms from the user's own role) get their plain wording only on a second click. The user wants to use them as live examples first and let the audience guess.
- **Slides 9 and 10 use the user's own slides** (LMC03 and LMC07) as good examples. Own examples belong on the later slides; the early ones stay generic.

## How to preview

Run a local web server in this folder and open it in a browser:

    python -m http.server 8765

Then open `http://localhost:8765`. Add a changing `?v=` to the URL, and bump the `?v=` on `style.css` in `index.html` after CSS edits, because browsers cache the stylesheet. The `#N` at the end of the URL jumps to slide N.

## The user's habits

- They reject most first drafts and change direction often. Offer a short list of options with a recommendation, then wait.
- They prefer simple: fewer boxes, fewer words, bigger text. Not every viewer is technical.
- They give feedback as annotated screenshots. Act on exactly what is circled or crossed out.
- They test in their own browser before anything is pushed, every time.

