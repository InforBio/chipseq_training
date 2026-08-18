# ChIP-seq training site — handoff notes

Paste this file's content (or just say "read HANDOFF.md") at the start of a new
conversation to pick up where things left off. Written 2026-08-18.

## What this is

A Quarto **website** (`_quarto.yml` at repo root) for a 4-half-day ChIP-seq
bioinformatics training (transcription factors + histone marks, taught via
Galaxy). One landing page (`index.qmd`, plain `html`) links to four
**revealjs** theory decks (`day1.qmd`–`day4.qmd`). Hands-on exercises are run
live in Galaxy and are *not* part of these decks — the decks are theory only.

Render with `quarto render` or `quarto preview` from the repo root.

## House style rules (apply to all files, including new content)

- **No em dashes.** Use a comma, parentheses, a period, or restructure the
  sentence instead. (One stray em dash already crept back into
  `_quarto.yml` line 7's `description:` field — "training — transcription
  factors" — worth fixing next time that file is touched.)
- **Middle dot `·`** is the house separator for titles/subtitles/footers
  (e.g. `"ChIP-seq in Galaxy · Half-day 1"`), not a hyphen or em dash.
- **Narrow vs. broad color identity is fixed**: narrow = blue `#2a78d6`,
  broad = orange `#eb6834`. Applied via `.narrow`/`.broad`/`.badge-narrow`/
  `.badge-broad` CSS classes (`theme.scss`). This pairing is the "fil rouge"
  (running thread) of the whole course: it resurfaces in a recap table at the
  end of Day 2, 3, and 4 ("Narrow vs. broad: thread update" / "...closes").
- Prefer positive-phrased sentences over "not optional" / "not necessary"
  double-negative constructions when writing slide copy.
- When the user makes a content edit and asks "more logical or not?" or
  "what do you think?", give a genuine, specific opinion (agree or push
  back with a reason) — not reflexive agreement.

## Known, permanent technical workaround (do not re-investigate)

Quarto 1.7.32 crashes (`rename ... No such file or directory` on
`index.html`) if **any** `format.revealjs` block exists at the project
(`_quarto.yml`) or directory (`_metadata.yml`) level in this mixed
html+revealjs website project — even a near-empty one. Root cause was never
isolated despite extensive testing (a structurally similar sibling project,
`ioc-r-2026`, does this safely and the difference was never found). The
user explicitly decided to stop investigating.

**Fix in place, do not undo**: every revealjs setting (theme, footer,
transition, include-after-body, etc.) is duplicated in full in each
`dayN.qmd`'s own YAML front matter. `_quarto.yml` must never contain a
`revealjs` key. Only revisit this if the user brings it up again (e.g.
after upgrading Quarto).

## File map

- `_quarto.yml` — project/website config (navbar, footer, `format.html`
  only). No revealjs block (see above).
- `index.qmd` — landing page, plain `html` format, `.hero` banner + a
  `.day-grid` of `.day-card` link cards (fenced divs + `.stretched-link`,
  not raw `<a>`, to avoid a Pandoc block-in-`<a>` bug).
- `day1.qmd` / `day2.qmd` / `day3.qmd` / `day4.qmd` — the four theory
  decks, `format: revealjs`, full per-page front matter (see workaround
  above). Each has a `## Topics` slide (renamed from "Today's session")
  with a short numbered list matching the deck's `#` section titles, and a
  callout giving the theory/hands-on time split.
- `styles.css` — non-revealjs (website) page styles: `.hero`, `.day-grid`/
  `.day-card`, `.stretched-link`.
- `theme.scss` — shared revealjs SCSS theme: `.narrow`/`.broad`/
  `.badge-narrow`/`.badge-broad`, `.callout` (+ `.warn`, `.pitfall`
  variants), `.open-question`, `.two-col`, `.small`, `.corner-logo`,
  `.home-button`.
- `home-button.html` — `include-after-body` partial injecting the top-left
  "← Home" button and top-right InforBio logo (both `position: fixed`,
  deliberately placed as siblings of `.reveal` so they stay pinned to the
  true viewport corner regardless of reveal.js's scaling transform).
- `.notes.md` — original French source planning doc (gitignored, read-only,
  not to be edited).
- `_extensions/emilhvitfeldt/{editable,arrows,shapes}` — the
  `quarto-revealjs-editable` extension, installed but currently **disabled**
  per page (`revealjs-plugins`/`filters` for `editable` are commented out
  in every deck's front matter) so content review isn't disrupted by
  accidental drag-edits. Re-enable per page if visual slide-layout editing
  is wanted again.

## Content state, deck by deck

**Day 1** (`day1.qmd`) — the most heavily reviewed/edited file, by both the
user directly and me, across many rounds. Current structure: What is
ChIP-seq measuring? → Designing an analyzable experiment (replicates,
controls, descriptive vs. comparative designs) → Bioinformatics pipeline
landscape (comparison table, then "Where this training sits in the
landscape" / why Galaxy + what's missing) → After sequencing: from reads to
a clean BAM (FASTQ → trim → align → filter, absorbed the old Appendix
section, which no longer exists as a separate section) → Finding your way
around Galaxy. Last exchange confirmed the user's L169/L184 title swap
("Nobody starts from a blank page" for the table slide, "Where this
training sits in the landscape" for the why-Galaxy slide) as a genuine
improvement — no outstanding disagreement there.

**Flagged but not yet acted on**: the "After sequencing" section grew to 6
slides across this review process; worth checking whether Day 1's theory
still fits its stated 45-minute budget once the deck is run through in
full.

**Day 2/3/4** — stable, not yet given the same close read-through/edit pass
that Day 1 got. Day 2 has an `{.open-question}` callout flagging that
cross-correlation (phantompeakqualtools) and FRiP tooling availability in
Galaxy is still unconfirmed — needs resolving before delivery. `index.qmd`'s
closing "Open items before delivery" section repeats this same open point
plus ChIP-R/EnrichedHeatmap/IDR workflow readiness.

## Open items / likely next steps

1. Continue the same close content-review pass on Day 2, 3, and 4 that Day 1
   just went through, if the user wants it (not yet requested).
2. Resolve before delivery: FRiP/cross-correlation tooling status in Galaxy,
   ChIP-R/EnrichedHeatmap wrapper readiness, IDR workflow readiness (tracked
   in `index.qmd`'s "Open items before delivery" and Day 2's open-question
   callout).
3. Double-check Day 1's theory timing now that "After sequencing" has grown.
4. Fix the stray em dash in `_quarto.yml`'s `description:` field next time
   that file is touched.
5. Delete this file (`HANDOFF.md`) once it's no longer useful, or update it
   instead of letting it go stale — treat it as a living note, not an
   archival record.
