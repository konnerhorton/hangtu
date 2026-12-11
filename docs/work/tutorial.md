# Tutorial: from a file to a parameter set

## Intent

### Goal
An engineer new to hangtu can follow one tutorial on the docs site from the example AGS file to the Terrace's
Mohr–Coulomb set, with each step's code, output and the reasoning an engineer signs off on. A CSV track does the same
steps from CSV files, so a user without AGS data never has to invent an input. The whole walk also runs as one
script in `examples/`. This resolves the rest of TODO #66.

### Why
- **Agents invented inputs from CSV files (TODO #66).** No page shows a CSV stratigraphy for `vertical_stress()`, or
  the triaxial and strength analyses from CSV. Every example starts from `site.ags`. The agent trial read `strata.csv`
  as the log (it is the geology map), then made up layer boundaries midway between tests.
- **The site stops short of what hangtu is for.** SPEC §1 says hangtu takes test data to a model-ready parameter set.
  Both getting-started pages stop at a plot. The selection guide goes from data to `mohr_coulomb_set()` in one block
  of code that assumes every earlier step.
- **The marimo copy (a later unit) needs a settled text to copy.** units-system's `system=` was built so the CSV
  track needs one unit declaration per file.

### Constraints
- **Example data is written from `site.ags`** by `tests/data/_make_examples.py`, and the CSVs are generated from it
  (Claude's memory: examples AGS first). The new `stratigraphy.csv` comes from the same `GEOL` rows as
  `p.stratigraphy()`, so the two tracks give the same numbers.
- **Units are declared, never guessed** (SPEC §2.6). Each CSV in the CSV track is read with `system=` and any
  exceptions in `units=`.
- **Judgments have no defaults** (SPEC §4). The tutorial loads `judgments.yaml` and says which choices it holds.
- **Published text cites no internal file** (CLAUDE.md). Each code block on the site is a file in
  `docs/site/examples/` that `docs/prepare_site.py` runs, so a broken step fails the docs build.
- **`examples/` scripts run against the built wheel in an empty folder** before each release (SPEC §12.1), so the
  script writes only to its working folder.
- **No new analysis or behavior.** If a step can't be done with what's built, that's a finding for TODO, not a
  change in this unit. The exception is the rename below.

### Out of scope
- **The marimo copy.** It's a separate later unit, where marimo's dependency group is decided (SPEC §12.1).
- **Other model sets** (Hardening Soil, Soft Soil, Hoek–Brown). They aren't built yet. Each one's unit can add a
  chapter.
- **The friction from the agent trials (TODO #69).** If the tutorial runs into one of those problems, it works around
  it and the item stays open.
- **The Alluvium's s_u.** It isn't part of the Mohr–Coulomb set. The selection guide already covers it.

### SPEC sections touched
- SPEC §12.1, the docs bullet: the tutorial is part of the site, and `examples/` holds its script.
- `docs/site/`: new tutorial pages and their files in `docs/site/examples/`. `zensical.toml` gets the nav entry
  (and `pymdownx.tabbed`, if open item 2 below is taken).
- `src/hangtu/examples/data/`: `strata.csv` is renamed `geology_map.csv`, `stratigraphy.csv` is new, and every
  reference to the old name is updated (about 75).
- `tests/data/_make_examples.py`: writes `stratigraphy.csv` and `geology_map.csv`.
- `examples/`: a new script for the whole walk.
- `CHANGELOG.md`, Unreleased: the tutorial, `stratigraphy.csv`, and the rename under Changed.
- `docs/TODO.md` #66: resolved, so it leaves the file.

### Decisions (intent review, 2026-11-28)
1. **AGS is the main track, with a CSV track for the same steps.** It is one walk, not two separate tutorials. The
   CSV track covers TODO #66's "a CSV example per analysis family" for the families on the way to the set: SPT,
   stratigraphy and vertical stress, triaxial, and shear box. Two full tutorials would double what has to be
   maintained.
2. **The marimo copy is a later unit.** This unit doesn't add a dependency. The notebook copies the text once it has
   settled.
3. **`strata.csv` becomes `geology_map.csv`,** with an entry under Changed in the CHANGELOG. It is example data at
   0.x, so an alias that keeps the old name isn't worth it.

### Open for the intent review
1. 🟡 **Pages.** Proposed: a "Tutorial" section in the nav between Getting started and Guides, with one page per
   stage:
   1. Read and check the file.
   2. Layers and vertical stress.
   3. The strength sources: SPT correlations, triaxial and shear box.
   4. Select the values and build the set.

   The alternative is one long page.
2. 🟡 **How the CSV track is shown.** Proposed: content tabs labeled "AGS" and "CSV" at each step where the input
   differs. This turns on `pymdownx.tabbed`. Steps after the data is read are the same for both tracks and have no
   tabs. The alternative is a fifth page, "The same from CSV files".
3. 🟡 **The script.** Proposed: `examples/ags_to_parameter_set.py`, the AGS track only, ending with a printed
   Mohr–Coulomb set and one sheet of the figures used along the way. The CSV track lives only on the site.
4. 🟡 **The getting-started pages stay** as they are: a five-minute first plot. Each one ends with a link to the
   tutorial.
5. 🟡 **Branch:** `tutorial`.
