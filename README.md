# Rudiment Trainer

A phone app for learning the 40 standard drum rudiments and keeping them.

- **Learn**: all 40 rudiments in five stages, ordered so each builds on the last. Each lesson walks you through five steps: look and listen, play along slow for 8 loops, ramp the tempo, recall the sticking from memory, then lock in your clean tempo.
- **Follow-along metronome**: notes fall down two lanes (left hand blue, right hand red) onto a hit line, with the full sticking strip underneath highlighting the current note. Accents, flams, drags, diddles and buzz strokes are all drawn and played. Count-in bar, click / hands / both sound modes, tempo ramp, and screen wake lock while playing.
- **Arsenal + spaced recall**: finished lessons go into your arsenal. Reviews come back on a schedule (1, 2, 4, 8, 16, 32 days) based on how you grade yourself, and each review starts with a from-memory sticking quiz on two big L / R pads.

Single file (`index.html`), vanilla HTML/CSS/JS, Web Audio with a look-ahead scheduler, no build step. Progress lives in the phone's localStorage (key `rudiments.v1`); Arsenal → Settings has Copy / Restore backup.

## Editing rudiments
Each rudiment's `seq` is one token per grid slot, beats split by `|`:
`R`/`L` tap, `>R` accent, `lR` flam, `llR` drag, `RR` two strokes in one slot, `R~` buzz, `-` rest.

## Deploy
GitHub Pages: Settings → Pages → Source "GitHub Actions" (the workflow in .github/workflows/pages.yml deploys every push to main). "Deploy from a branch" with main / root also works. Open the Pages URL in Safari, then Share → Add to Home Screen.
On iPhone, if you hear nothing, flip the ring/silent switch off.
