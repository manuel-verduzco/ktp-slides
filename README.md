# Simple is better: slides

A talk about presenting results to the people who decide, as a plain HTML deck. No build step, no dependencies: open `index.html` in a browser (Chrome or Edge recommended) and press `F` for fullscreen.

## Keys

| Key | What it does |
| --- | --- |
| Right arrow, Space, Enter, click | Next step, then next slide |
| Left arrow, Backspace, click on the left edge | Back |
| `N` | Show or hide the speaker notes |
| `F` | Fullscreen |
| Home / End | First or last slide |

The URL hash follows the slide (`index.html#3`), so a refresh keeps your place.

A small slide number sits in the bottom-right corner (just the number, hidden on the first and last slides). It is set in `deck.js` and `#num` in `style.css`.

## The slides

1. **Title.** The words rise in, and the colour strip wipes down the right edge.
2. **About me.** A scattered picture collage, no text on the slide and no clicks. Every picture glides in together as the slide arrives: family, Mexico flag, home, cooking, the beach, Bar Casi and tennis, plus the career side (biomedical engineering with a Tecnológico de Monterrey badge, data science with a University of Essex badge, MEL Aviation Ltd with an Innovate UK badge). The talking points are in the speaker notes.
3. **We get hooked on the technical details.** Common data science and AI jargon (fine-tuning, feature extraction, embeddings and so on) drifts around the headline. Click once: it scatters and the second line lands.
4. **LMC01 "Currently".** Full screen, with a slow push-in.
5. **LMC07 "Our final workflow".** Pushes in from the right.
6. **Both.** The workflow shrinks aside and the flowchart slides in next to it. Click to reveal the verdicts.
7. **It's your project. Lead with your results.** Gather, Build and Results in a row. Click: Results grows and swallows the other two, then two bullets: have extra slides prepared for the details in case you get asked, and you can always expand inside your Executive Summaries.
8. **Say it in plain words.** Four jargon terms in white bubbles. First click: green plain-language versions slide out of the first two (Fine-tuning, Overfitting), top to bottom. Second click: the last two (NSN, NCAGE, from your own role) get theirs. Hold the second click to use them as live examples first.
9. **Plain words: 3000x.** Your LMC03 "3000x faster" slide, full frame, with a green "Example 1" pill.
10. **Plain words: Tool, Purpose, Impact.** Green "Example 2" pill. Your LMC07 scraper-tool slide, as originally presented (CSIS name, MELCOM logo and the three figures for lines, hours and salaries blurred).
11. **Say what you would do next.** Intro, same layout as slide 8. Red "Wait to be asked": three questions the room would ask (Next step? What do you need? By when?). Click: green "Say it first" answers slide out beside them (example wording only).
12. **Say what you would do next: LMC07 example.** Green "Example" pill, then your LMC07 "Future action" slide in the slide-4 frame, showing only the three main points. Click: the sub-points wipe in from the top. The two images are the full slide and a copy with the sub-points painted out (no names, no money, no CSIS or MELCOM).
13. **Closing 1: LMC meetings are the perfect place to practise your craft.** No click. The title, then three green bubbles arrive one after another: "Lead with your result", "Say it in plain words", "Say what you would do next".
14. **Closing 2: Same person. Two years apart.** No click. By itself, one item after the other: the title, the LMC01 flowchart ("Then") with the arrow, the LMC07 workflow ("Now"), then "It's all about trying and practising."
15. **Closing 3: Simple is better.** Dark blue, two steps. Before the click: "Next meeting, don't overcomplicate it." rises in, then "Simple is better." arrives by itself after about 1.4 seconds, same size. One click: the text slides to the left and shrinks a little, and a QR code for the presenter's LinkedIn profile appears on the right with "Scan to connect on LinkedIn".

## Moving things around

- Each slide is a `<section class="slide">` in `index.html`.
- `data-transition` on a slide sets how it arrives: `fade`, `push`, `zoom` or `none`. On the way back, the later slide's transition plays in reverse direction.
- `data-steps="N"` gives a slide N clicks; any element with `class="show-1"` (or `show-2`) appears at that click.
- Slide-specific motion lives in `style.css`, under the slide's comment heading. Everything uses CSS animations, so you can edit timings there.
- `data-notes` holds the speaker notes.

## Save as PDF

In the browser, print the page (Ctrl+P), choose "Save as PDF", set margins to None and turn on "Background graphics". Each slide prints on its own page, in its final state.

## Assets

- `assets/img/` holds slides exported from your own LMC01, LMC03 and LMC07 decks. They were checked for money values, names and email addresses before being included, and the internal system name (CSIS) was masked on those two. The scraper-tool slide (slide 10) is the original with the CSIS name and the MELCOM logo blurred; the numbers (lines processed, labour hours, salaries) are blurred too.
- The About me photos (`photo-*.jpg`, `mexico-flag.webp`) are your own, except the biomedical and data science pictures, which look like stock photos (check the licence). The logos (`logo-*.png`, `mel-aviation-logo.png`) are the Tecnológico de Monterrey, University of Essex, Innovate UK and MEL Aviation Ltd logos. The family photo and two others show people, so check you are happy with them being public.
- `Simple-is-better-backup.pdf` is a 22-page still copy of the deck for use if the website goes wrong. It shows each click state of slides 3, 7, 8, 11, 12 and 15 (with the QR code on the last page) and one page for every other slide. It is made from screenshots, so the text is not selectable and About me does not float. Rebuild it if slides change.
- `assets/img/linkedin-qr.png` is the QR code on slide 15. It links to the presenter's LinkedIn profile and was made as a plain static code; replace the file to change it.
- `favicon.svg` is the browser-tab icon: the green, amber and red strip from the closing slide.
- `assets/fonts/` holds DM Sans (SIL Open Font License, licence text included).

## To do

- Nothing outstanding on the habits: all three now have a slide (7 and 8 to 10 for the first two, 11 and 12 for the third).
