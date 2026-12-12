# Aravinda Sai: portfolio

A single-file site (`index.html`). Your photos and the 94 hero turntable frames are embedded; GSAP, ScrollTrigger, Lenis and the fonts load from cdnjs / jsDelivr.

## Deploy
- **Netlify:** drag this folder onto https://app.netlify.com/drop
- **Vercel:** `npx vercel` inside this folder (framework preset: Other, no build step)
- **GitHub Pages:** push the folder to a repo, then Settings → Pages → deploy from the main branch, root folder

## Things to edit (all near the top of the `<script>` in index.html)
| Constant | What it does |
|---|---|
| `PHRASES` | The 3 hero headlines + taglines that cycle while scrolling |
| `ROWS` | Skill chips in the 3 scrolling rows |
| `EXPERT` | The 4 expertise cards |
| `PROJ` | The 4 project cards. Each has an `art` type (`bars`, `donut`, `gauge`, `rows`) that picks its animated chart illustration |
| `CERTS` | Certifications. Years for Advanced Excel, MS Excel and the Microsoft/LinkedIn course were not on the resume, so they are blank |
| `FORM_ENDPOINT` / `FORM_ACCESS_KEY` | Optional form backend. Web3Forms: endpoint `https://api.web3forms.com/submit` + your access key. Formspree: endpoint `https://formspree.io/f/<id>`, key empty. Left empty, the form opens a prefilled email (mailto) |
| `HERO_FRAMES` | Optional scroll-scrubbed hero video (below) |

## Hero turntable video
The hero already scrubs through 94 frames from your Google Flow clip (embedded in a `<script>` near the end of index.html as `window.HERO_FRAME_DATA`).
To swap in a sharper export (1080p looks noticeably crisper than the 640x360 clip):
1. `./make-frames.sh new-hero.mp4 110 1280` (writes `frames/frame_001.webp` ...)
2. In index.html delete the `window.HERO_FRAME_DATA=[...]` script block. The page then loads `frames/frame_NNN.webp`; set the fallback `count:0` in `HERO_FRAMES` to your frame count.

## Intro
The black "Hello / నమస్కారం / नमस्ते" title sequence is pure CSS (the `#intro` block near the top). Change the words in the three `.word` divs; timing is the `animation-delay` values. Visitors can skip it (button or Esc); it is skipped automatically for people who turn on reduced motion.
