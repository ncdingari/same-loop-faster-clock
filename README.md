# Same Loop, Faster Clock

**What AI Changes, and Does Not Change, in How Science Gets Done**
A Reveal.js seminar deck for faculty colleagues (physics, chemistry, mathematics, biology) by Narahara Chari Dingari, Ph.D. About 45 minutes plus Q&A.

Thesis: the research loop (question → prior art → hypothesis → test → write → criticism) is centuries old. AI speeds up each turn of it, and verification becomes the bottleneck.

## Structure (16 slides, pyramid principle)

Governing message: AI speeds every turn of an old research loop, so verification becomes the bottleneck.

1. Title · 2. Academic lineage · 3. From Quantum Physics to AI Leadership (reused from *Equations to Intelligence*)
4. Executive summary: the answer up front, three pillars
5–7. The loop and today's baseline: patent-examiner hook with the history timeline, the six-stage loop, faculty time-use data
8–9. Pillar 1, Discover: today vs. with AI vs. what you verify; deep dive on the novelty false negative
10–11. Pillar 2, Do: derivations, experiments, simulation, analysis; deep dive on checking a simulation against a known answer
12. Pillar 3, Disseminate & serve: writing, publishing, grants, advising, teaching, refereeing
13–15. So what: verification is the bottleneck, case study, close with five habits
16. Questions, with QR codes to Google Scholar, arXiv, ResearchGate and ORCID

The 31-slide first version is tagged `v1-31-slides`.

## Project layout

- `index.html`: Reveal.js runtime, theme (matching *Equations to Intelligence*), the official SciEncephalon AI logo, and the journey-map animation on slide 3.
- `slides.md`: slide content, separated by `---`. Speaker notes follow `Note:` and list their sources.
- `images/`: portraits and logos reused from the intro deck. Every diagram is HTML, CSS or inline SVG.

## Run locally

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080 . Press `S` for speaker notes and `O` for the overview.

## Deployment

GitHub Pages deployment is configured in `.github/workflows/static.yml`. It publishes on every push to `main`.
