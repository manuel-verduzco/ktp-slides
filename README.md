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
2. **We get hooked on the technical details.** Common data science and AI jargon (fine-tuning, feature extraction, embeddings and so on) drifts around the headline. Click once: it scatters and the second line lands.
3. **LMC01 "Currently".** Full screen, with a slow push-in.
4. **LMC07 "Our final workflow".** Pushes in from the right.
5. **Both.** The workflow shrinks aside and the flowchart slides in next to it. Click to reveal the verdicts.
6. **It's your project. Lead with your results.** Gather, Build and Results in a row. Click: Results grows and swallows the other two, then two bullets: have extra slides prepared for the details in case you get asked, and you can always expand inside your Executive Summaries.
7. **Say it in plain words.** Four jargon terms in white bubbles. First click: green plain-language versions slide out of the first two (Fine-tuning, Overfitting), top to bottom. Second click: the last two (NSN, NCAGE, from your own role) get theirs. Hold the second click to use them as live examples first.
8. **Plain words: 3000x.** Your LMC03 "3000x faster" slide, full frame, with a green "Example 1" pill.
9. **Plain words: Tool, Purpose, Impact.** Green "Example 2" pill. Your LMC07 scraper-tool slide, as originally presented (CSIS name, MELCOM logo and the three figures for lines, hours and salaries blurred).
10. **Say what you would do next.** Intro, same layout as slide 7. Red "Wait to be asked": three questions the room would ask (Next step? What do you need? By when?). Click: green "Say it first" answers slide out beside them (example wording only).
11. **Say what you would do next: LMC07 example.** Green "Example" pill, then your LMC07 "Future action" slide in the slide-3 frame, showing only the three main points. Click: the sub-points wipe in from the top. The two images are the full slide and a copy with the sub-points painted out (no names, no money, no CSIS or MELCOM).
12. **Closing 1: LMC meetings are the perfect place to practise your craft.** No click. The title, then three green bubbles arrive one after another: "Lead with your result", "Say it in plain words", "Say what you would do next".
13. **Closing 2: Same person. Two years apart.** No click. By itself, one item after the other: the title, the LMC01 flowchart ("Then") with the arrow, the LMC07 workflow ("Now"), then "It's all about trying and practising."
14. **Closing 3: Simple is better.** Dark blue, two steps. Before the click: "Next meeting, don't overcomplicate it." rises in, then "Simple is better." arrives by itself after about 1.4 seconds, same size. One click: the text slides to the left and shrinks a little, and a QR code for the presenter's LinkedIn profile appears on the right with "Scan to connect on LinkedIn".

## Moving things around

- Each slide is a `<section class="slide">` in `index.html`.
- `data-transition` on a slide sets how it arrives: `fade`, `push`, `zoom` or `none`. On the way back, the later slide's transition plays in reverse direction.
- `data-steps="N"` gives a slide N clicks; any element with `class="show-1"` (or `show-2`) appears at that click.
- Slide-specific motion lives in `style.css`, under the slide's comment heading. Everything uses CSS animations, so you can edit timings there.
- `data-notes` holds the speaker notes.

## Save as PDF

In the browser, print the page (Ctrl+P), choose "Save as PDF", set margins to None and turn on "Background graphics". Each slide prints on its own page, in its final state.

## Assets

- `assets/img/` holds slides exported from your own LMC01, LMC03 and LMC07 decks. They were checked for money values, names and email addresses before being included, and the internal system name (CSIS) was masked on those two. The scraper-tool slide (slide 9) is the original with the CSIS name and the MELCOM logo blurred; the numbers (lines processed, labour hours, salaries) are blurred too.
- `assets/img/linkedin-qr.png` is the QR code on slide 14. It links to the presenter's LinkedIn profile and was made as a plain static code; replace the file to change it.
- `favicon.svg` is the browser-tab icon: the green, amber and red strip from the closing slide.
- `assets/fonts/` holds DM Sans (SIL Open Font License, licence text included).

## To do

- Nothing outstanding on the habits: all three now have a slide (6 and 7 to 9 for the first two, 10 and 11 for the third).
