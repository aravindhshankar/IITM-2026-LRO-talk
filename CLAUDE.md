# IITM 2026 seminar — working rules for Claude

Follow the `beamer-talk` skill (live copy `~/.claude/skills/beamer-talk`, kit copy in
`beamer-talk/`) for style, work loop, building and alignment. This file only adds what is
specific to this talk. Update it when the user changes how we work.

## What this is
A global refactor of the 1-hour seminar in `../BolognaMiniMeeting/1-hr/` (do not edit that deck;
borrow frames by copying) on Andriyakhina, Shankar, Senthil, Shi, "Theory of criticality-enabled
U(1) symmetry breaking in a class of 1+1D systems", arXiv:2609.38581 (`2609.38581.pdf`, gitignored).
Model deck for language, highlights and colour use: `../RBM_NQS_ising_basis/`
(`talk_NQS_basis_dependence.tex`, PDFs in `releases/`): ▶ lists of short telegraphic lines,
each led by a highlighted key phrase.

Slide numbers: when the user says "slide N" they ALWAYS mean the footer number N (as in "N/total") (user, 2026-12-09).
Current deck and plan (the "Current deck" list uses footer numbers): see `notes/talk_notes.md`, section "Current deck" (kept up to date after
every change; the user may /clear at any time).

## Start of a session
1. Read `notes/talk_notes.md` (paper facts, figure index, notation, decisions, Q&A, open items).
2. Do NOT re-read the PDF unless a fact is missing from the notes; add anything looked up.
3. `git status` / `git log --oneline -10`: uncommitted changes may be the user's own hand
   edits, so ask before overwriting or committing them.

## Talk-specific rules
- No AI speak (user, 2026-12-08, "a general rule for life"): never write contrast-reveal sentences such as "It is not X, it is Y", "X alone is not enough: it is Y that does it", "not just X but Y", or similar rhetorical set-ups. State the fact plainly. Applies to slides, notes, speaker notes and chat. No teaser set-ups either (user, 2026-12-09): a set-up followed by a colon twist or verdict, such as "Try $S^+$: the charge sector spoils it", "The catch: ...", "Enter X", "Here is the twist", signposts such as "Next, our work: ...", or a question that the next words answer. Write the result itself: "$S^+$ decays as a power law".
- Focus: the user's own work = LATTICE MODEL, BOSONIZATION AND NUMERICS (itinerant fermion
  chain, DMRG/iDMRG). The co-authors' field theory incl. large N: ideas and results only, no
  saddle-point details in the main deck (backup only).
- One notation for θ, φ (see notes, "Notation").
- Hamiltonian term colours (`talk/macros.tex`): hopping `cT`=spinach, on-site `cU`=burnt
  orange, same-spin `cVpp`=olive, opposite-spin `cVpm`=orchid. Electrons are TikZ pics
  `eup`/`edn` on `site` discs.
- Lattice model facts: ΔV = V+- − V++ (V++ fixed); FM when opposite-spin repulsion wins.
- Categories (`talk/macros.tex`): Luttinger liquid `cLL` (blue), critical point `cQCP` (red),
  ferromagnet `cFM`. Avoid tomato highlights on slides with the red QCP curve.
- Fewer equations, more pictures: the user found section 2 "too full of equations" (2026-12-08).
- Section 2: the first two frames are "Why the ferromagnet orders: ..." (no Nahum); the Nahum frames
  are titled "Nahum transition: <name>" (user, 2026-12-08/09).
- Section 2 flow (user, 2026-12-09): SU(2) FM (no V(ψ)) → lower to U(1)⋊Z2 → λ2, λ4 relevant, RG to the
  interacting fixed point λ4* (z ≈ 2, LRO) → S^z/θ trade fluctuations → Lifshitz form ψ = ∂xφ → large N.
- Animations: Animations that reduce density REPLACE the previous step in the same place (\only, fixed-height box): show step A, then delete it and show B there; keep only the important result (e.g. the full action) and build below it (user, 2026-12-10).
- Make explanations visual: mark every symbol (e.g. ψ = S^z/S) on the figure it belongs to
  (user, 2026-12-08).
- Keep `notes/talk_notes.md` ("Current deck", "Decisions") and this file up to date after every
  change, before reporting to the user: the user may /clear at any time (user, 2026-12-08).
- Own paper: may be cited more than once, but don't overdo it (user, 2026-12-09; was "once").
- Nahum, arXiv:2506.21540: cite roughly 3-5 times, not on every slide (user, 2026-12-09).
- Cite Shimomura & Kawabata, arXiv:2610.06682 (2026) together with Chepiga & Essler, arXiv:2609.31319
  (2026) (other numerical evidence: spin-1/2 and spin-1 chains) (user, 2026-12-09).
- The stretched exponential gets its own arc: Lifshitz φ_s sector intractable → large-N promotion →
  predictions for both vertices → DMRG tests both (user, 2026-12-09). Facts in
  `notes/nahum_notes.md` (full text `notes/papers/nahum_2506.21540.txt`; read the notes first).
- Cite Radzihovsky, Kuklov, Prokof'ev, Svistunov PRL 131, 196001 (2023) (Gaussian Lifshitz theory
  with U(1) LRO) where the Lifshitz theory is introduced (user, 2026-12-08).
- Thank-you slide: photos in `talk/ragazzi/`.

## Layout
```
notes/talk_notes.md     facts, figures, notation, decisions, Q&A, open items
notes/nahum_notes.md    Nahum 2506.21540 facts (equations, refs)
talk/talk.tex           main file (\input lines only); preview.tex for one section
talk/sections/NN_*.tex  one file per part
talk/figures/paper_*.png  400-dpi crops from the arXiv PDF (map in the notes)
talk/ragazzi/           collaborator photos
beamer-talk/            kit copy of the skill
```
