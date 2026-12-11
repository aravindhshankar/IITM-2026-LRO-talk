# Builder lessons (beamer-talk)

Mistakes the slide builder made and Opus or the user had to fix. The builder reads this file
at the start of every session. Opus appends a line each time it spots a new one, so the same
mistake never comes back. One line per lesson, with the date and a short example.

## Labels and annotations
- Every label sits right next to the thing it names: a curve's name goes at the start of the
  curve, an annotation at the feature it describes. (2026-11-24: step-size labels floated at
  the far left, away from any step.)

## Spacing
- A bullet that belongs to a picture sits right next to it: size the column to the picture, no wide empty gap between a sketch and its text. (2026-12-09: "break SU(2)" bullet far right of the small sphere.)
- The last element must clear the grey citation and footer; if a column overflows, shorten or wrap text before shrinking fonts, and never let a short last word wrap alone. (2026-12-09: "unstable" alone on a line, left column into the citation.)
- A label on a plot never crosses a curve. Put it at the curve's end or in clear space,
  then check the render. (2026-11-24: "critical point" sat on the parabola.)
- No element touches or starts on another one; leave a clear gap between curves, electrons,
  lines and labels. (2026-11-24: φ_c curve began on the chain line.)

## Colour
- Category colours (cLL, cQCP, cFM) only for regimes; a generic vector or symbol never borrows one. (2026-12-09: Bloch-sphere spin n drawn in cLL.)
- A symbol has ONE colour everywhere on the slide: formula, picture and label. Check every
  \color against the spec. (2026-11-24: φ_s orchid in cartoon, cFM in formula.)

## Alignment
- A sub-line under a centred box or formula is centred too, never indented by hand.
  (2026-11-24.)

## Legibility and impact
- Borrowed plots are the evidence: make them as large as the space allows (fill the column height), keep captions to one line and put the source in grey inside that caption, not as an extra tiny line. (2026-12-10: two lattice plots at 2.6cm with spare space above.)
- The point of a small picture must be obvious at a glance at slide size. If the picture
  shows a difference (↑ sea filled higher than ↓), exaggerate it and make the picture fill
  its tile. A tiny drawing in a big empty box reads as weak. (2026-11-24: hopping tile.)
- Large tinted tiles with little inside look empty and generic. Size containers to their
  content, or make the content fill them. (2026-11-24.)
- Don't overcorrect: "make it bigger" means in proportion to its neighbours, not dominating
  the slide. (2026-11-24: the hopping bands grew bigger than the chains they explained.)
- Parallel items (verdicts, labels for each term) share ONE format and ONE place. Don't move
  one into a caption somewhere else. (2026-11-24: "t: costs" sat apart from the U/V list.)

## Equations
- A key equation that doesn't fit a column gets the full text width, with the picture moved
  beside a shorter block. Never split it over two lines with a \phantom indent. (2026-11-24:
  H_s with the next terms.)
- Use \frac, not \tfrac, for fractions in displayed key equations: a tiny 1/K_s is unreadable.
  (2026-11-24.)
- Annotate parts of one equation in ONE consistent way, e.g. underbraces for both the term
  that vanishes and the new terms. (2026-11-24.)

- Never shrink the slide's key formula below \small to make it fit a column: change the layout
  instead (full-width row). (2026-11-24: S+ in \scriptsize on 'Which operator orders?')

## Balance
- A fixed-height box for a replaced working area is top-aligned ([t]) and only as tall as its tallest step; a centred tall box leaves a hole under the list. (2026-12-10: backup derivation equation floating far below its headline list.)
- After the last overlay, the content block is vertically balanced: no big empty band at the
  bottom, and an inset sits close to what it explains, not floating far below. (2026-11-24.)

## Physics in pictures
- Arrows imply processes. Never draw an arrow that suggests a process the model does not
  have. (2026-11-24: an arrow from the ↓ band to the ↑ band beside "hopping t" read as
  spin-flip hopping, but t is same-spin hopping.)

- Changing one step of a cumulative curve (a staircase) changes only what lies AFTER it.
  Check that the part before the change is unchanged in the render. (2026-11-25: flipping
  one tanh sign also shifted φ_s to the LEFT of the flipped spin.)
- A small but key feature (a jump of √(2π)) must be big enough to see: scale that curve's
  step height up rather than leave a 3 mm arrow. (2026-11-25.)

## Take-away lines
- No \tk by default. Only add one when the spec asks for it. (2026-11-24.)

## Self-review scope
- Render and look at EVERY overlay of every frame you touched, not only the first and last; report which ones you checked. (2026-12-09/10: several reports said overlays were not viewed.)
- View EVERY overlay step you render, not only the first and last. (2026-11-25.)
- Text under a heading (e.g. "rotates under U(1)" under a candidate) is centred under that
  heading; two side-by-side candidates sit in two equal columns. (2026-11-25.)
- Sibling tiles carry the same rows in the same order (θ line, then φ line in both). (2026-11-25.)
- No empty band above the \tk: spread the content vertically. (2026-11-25.)
- A small sketch that floats in a corner, away from what it explains, is worse than no sketch:
  drop it. (2026-11-25.)
- Cite the speaker's own paper once (on the first slide that borrows its figures), not on every
  slide; a lone self-citation on a slide looks odd. (2026-11-26.)
- Re-read the file before reworking it, and never re-add something Opus or the user removed
  since your last round (a citation came back on slide 8). (2026-11-26.)
- 2026-11-26: labels that compare two rows (costs/saves going from row A to row B) sit centred between the rows, not level with one of them. Every borrowed figure gets its grey citation under it.
- 2026-12-08: a small drawing that illustrates a line of text sits right next to that text (inline after the highlight), not in a separate column at the far edge. Sibling bullets in two columns get the same line count: break lines deliberately so no bullet wraps by one word.
- 2026-12-08: never use negative \vspace to squeeze a frame: it made chain arrows touch the highlight boxes below. Trim positive gaps or shorten text instead; a line the drawing already shows ("quantum fluctuations on Néel") can go.
- 2026-12-08: signs and conventions must agree across frames: if one frame has S_B = iS∫(1−ψ)∂τθ, the Gaussian action and the Lagrangian on later frames carry −iψ∂τθ (total derivative dropped). Check each new equation against the ones already in the deck.
- 2026-12-08: labels must not sit on the curve or drawing they name (the "z=1" label lay on its dashed line; the ψ label on the sphere collided with ϑ). Put labels outside the drawing, with a leader if needed.
- 2026-12-08: a figure symbol must be marked where it is used: when a slide defines ψ = S^z/S, show ψ on the sphere drawing.
- 2026-12-08: an axis label ran off the right edge of the slide (log x on "criticality enhances order"): check plot labels against the page edge; put an axis label below the arrow tip when the column is narrow. Break text lines in a narrow column deliberately (one idea per line), never mid-formula.
- 2026-12-08: a TikZ picture wider than its column (7 sites at x=0.8cm in a 0.46 column) pushed the sibling column and put the two heading boxes out of level: compute picture width from the column width (0.46\textwidth ≈ 5 cm) and use columns[T] for sibling pictures with headings.
- 2026-12-09: \uncover on pieces inside a bracket leaves the closing bracket dangling far right at early steps. Put \only<k>{\Big]} right after the last visible piece of each step (one bracket per step, so the width stays constant). Also write lattice terms with site indices (n_{i\sigma}n_{i+1,\sigma}), never a bare prime.
- 2026-12-09: in a narrow side column, ▶ items wrapped raggedly ("correlator :" alone on a line, "large-N / prediction"). Put the highlight on its own line, then \\ and a short formula or phrase that fits one line; put a long definition full width above the columns.
- 2026-12-09: a derivation slide must not pile up every step (the term-by-term table was a "monstrosity"): one working area replaced (\only) at each step, plus a small summary that accumulates.
- 2026-12-09: after slimming a frame, check the vertical balance: the citation line sat in the middle of the page with an empty band below ("Near ΔV_c"); spread the content (top \vspace, itemsep) so the citation ends near the footer.
- 2026-12-09: inside a TikZ \foreach list, "$z=1$" rendered with stretched spacing ("z   =   1"): write $z{=}1$ in node text passed through \foreach. After building, check the page is balanced (empty bottom band on the easy-plane frame).
- 2026-12-11: audience poll: borrowed plots on slides 13, 17, 26 sat small with an empty band below (slide 13's citation then ran into the \tk box once enlarged): size the plot to the free height and check the citation clears the \tk. A symbol already used in the deck (ψ = S^z/S) must not name something else earlier (ψ = √ρ0 e^{iθ} on slide 4 → Φ). No undefined symbols in tile captions (K on slide 12).
