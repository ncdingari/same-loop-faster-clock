# Same Loop, Faster Clock

**What AI Changes, and Does Not Change, in How Science Gets Done**
A Reveal.js seminar deck for faculty colleagues (physics, chemistry, mathematics, biology) by Narahara (Chari) Dingari, Ph.D. About 45 minutes plus Q&A.

Thesis: the research loop (question → prior art → hypothesis → test → write → criticism) is centuries old. AI speeds up each turn of it, and verification becomes the bottleneck.

## Structure (31 slides)

- Opening: title, academic lineage, career map (reused from *Equations to Intelligence*), the patent-examiner hook, the loop, and the history timeline
- Act 1, "How we work today": time-use data and where the friction sits in the loop, plus advising, teaching and service
- Act 2, "How we could work with AI": one slide per stage. Each shows today vs. with AI, examples from four disciplines, and what you still verify
- Case study, pitfalls, five Monday habits, close, and questions

## Project layout

- `index.html`: Reveal.js runtime, theme (matching *Equations to Intelligence*), the SciEncephalon AI wordmark, and the journey-map animation on slide 3.
- `slides.md`: slide content, separated by `---`. Speaker notes follow `Note:` and list their sources.
- `images/`: portraits and logos reused from the intro deck. Every diagram is HTML, CSS or inline SVG.

## Run locally

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080 . Press `S` for speaker notes and `O` for the overview.

## Deployment

GitHub Pages deployment is configured in `.github/workflows/static.yml`. It publishes on every push to `main`.
