# 🧬 Central Dogma Dash

An interactive, mobile-friendly molecular biology game for undergraduate students. Race through **transcription**, **translation**, and a **mutation-classification boss round** — all in one self-contained HTML file with a rotating 3D DNA helix, combo scoring, hearts, timers, and light/dark themes.

**No build step, no dependencies, no backend.** It's a single `index.html` file you can open directly or publish with GitHub Pages.

## Concepts covered
- Transcription: DNA template → mRNA, base-pairing rules (A↔U, T↔A, G↔C, C↔G)
- Translation: mRNA codons → amino acids, start/stop codons, ribosome logic
- Point mutations: silent, missense, nonsense, and frameshift mutations

## Play it locally
Just double-click `index.html`, or serve it:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publish on GitHub Pages (free hosting)
1. Create a new GitHub repository (e.g. `central-dogma-dash`).
2. Upload `index.html` (and this `README.md`) to the repository root — via the GitHub web UI ("Add file → Upload files") or:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add Central Dogma Dash game"
   git branch -M main
   git remote add origin https://github.com/<your-username>/central-dogma-dash.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. Wait ~1 minute, then your game is live at:
   `https://<your-username>.github.io/central-dogma-dash/`

## Customizing
All game content lives near the top of the `<script>` block in `index.html`:
- `DNA_TEMPLATE` — the DNA sequence used in Level 1
- `LEVEL2_CODONS` — the codon-to-amino-acid list for Level 2
- `BOSS_QUESTIONS` — the mutation-classification questions for the boss round

Change these arrays to build new gene rounds without touching any other code.

## Tech notes
- Pure HTML/CSS/JS, no external libraries — works offline once loaded (Google Fonts require internet on first load only).
- High scores are saved locally in the browser via `localStorage`.
- Sound effects are synthesized in-browser with the Web Audio API — no audio files needed.
- Respects `prefers-reduced-motion` for accessibility.
