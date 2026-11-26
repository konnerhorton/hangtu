# M23 (c): E′ and ν′ selected and in the Mohr–Coulomb set; P20

## Intent
M23 is wave 5's first milestone (SPEC §1.3), in four units (`STATUS.md`). (a) read the lab's E50 into `p.triaxial()`;
(b) gave hangtu's own E50, Rf and ψ from the readings. This unit, (c), is stage B to D for sheet 08 on the lab and
SPT routes: the conversions that turn each source into a drained E′, the selection of E′ and ν′ per geology unit, and
their place in `mohr_coulomb_set()`, drawn as P20. (d) builds the Hardening Soil set.

### Goal
An engineer has E′ estimates from every source in hand, each named by where it came from and how it was converted,
compares them against depth on one figure (P20), selects E′ and ν′ per geology unit, and gets them in the
Mohr–Coulomb set with their provenance, where the set today gives them blank ("derived values come with wave 5").

### Why
- **The Mohr–Coulomb set is incomplete without E′ and ν′.** `mohr_coulomb_set()` (M18 f) gives them only from a
  `value` selection; `select()` allows "no source" only because nothing measured E′ yet (`statistics.md` §6–7).
- **The sources exist but none is an E′ yet.** The registry keeps them apart on purpose (SPEC §5, "names keep unlike
  values from pooling unawares"): `secant_modulus_at_50_percent_peak` (b) and the lab's
  `reported_secant_modulus_at_50_percent_peak` (a) are Eu50 on a CU stage and E′50 on a CD one; `constrained_modulus`
  (M19 c1) is Eoed; only the two SPT correlations (M13 b3) write `drained_youngs_modulus`. Selection reads one
  registry column per parameter, so each source needs a stated conversion into `drained_youngs_modulus`.
- **The example needs both routes.** On `site.ags`, TRC (coarse) has 12 CD and 3 CDM stages and SPT; ALV (clay) has
  3 CU and 11 UU stages and all 25 oedometer increments (counted 2026-11-26). TRC's E′ comes from E′50 directly;
  ALV's needs ν′, for CU's Eu50 (sheet 08 §5.4, [V]) and for Eoed.
- **ν′ has no measured source.** Neither AGS 4.2's `TRET` nor the readings carry radial strain, and ν′ from K0
  (sheet 08 §5.5, [V]) waits on K0 (M20 a). So ν′ is a `value` selection with a reason, and the conversions read it.
- **P20 was planned for this** (`docs/plots/README.md`, batch 3: "modulus against depth from multiple sources"), and
  (b) decision 6 kept the stiffness figure for this unit.

### Constraints
- **Drained and undrained stay apart** (sheet 08 pitfalls, sheet 11 §7): a converted value is a new row with
  `conversion_name` and its inputs, as `friction_angle_from_shear_box()` does (SPEC §5); the Eu50 row is kept.
- **The conversions are rules, ν′ a judgment** (SPEC §4, "three kinds of choice"). Isotropic elasticity with G
  unchanged is the stated rule (PLAXIS Material Models Manual §2.4, Eq. 2–49, §3.3.3 Eq. 3–12, [V] in sheet 08).
  Its ν′ has no default.
- **Strain level is the user's call, and visible.** E50 is a secant at half the peak, Eoed a 1-D tangent over one
  increment, an SPT E′ a "first order estimator": P20 and the provenance say which each value is. hangtu doesn't
  rescale one to another's strain level.
- **The set holds constants** (SPEC §5, the model-set base): a trend in E′ with depth stays an error in the set;
  P20 shows the trend so the engineer sees what a constant hides.
- **Citations verified before they go in** (SPEC §2): the Eoed → E′ relation is in neither sheet yet with a [V] tag
  and is checked against a source in the spec step.
- **Golden values by hand** for each conversion, and the example's E′ per unit worked out in the spec.

### Scope
- 🟡 One public conversion, `ht.analysis.drained_youngs_modulus_from_tests()` (name checked in the spec step), on
  `p.triaxial()`, `triaxial_stiffness_from_readings()` and `oedometer_increments()` rows. It writes
  `drained_youngs_modulus` with `conversion_name`:
  - CD stages' E50: taken as E′ for primary loading (PLAXIS: E50 for MC on loading paths, sheet 08 §1, [V]), with no
    ν′;
  - CU stages' Eu50: E′ = 2(1 + ν′) Eu / 3 (νu = 0.5), with ν′ from the selection;
  - Eoed: E′ = Eoed (1 + ν′)(1 − 2ν′) / (1 − ν′), with ν′ from the selection, 🟡 at the increment spanning σ′v0
    only, or every loading increment with its stress (decided in the spec);
  - UU stages and unconfined tests: left out with a reason (disturbed, low; sheet 08 pitfalls) 🟡, or converted like
    CU.
- 🟡 ν′ read from the `selection` of `drained_poissons_ratio` (a `value` per geology unit), so one ν′ per unit is used
  by the conversion and appears in the set. Rejected for now: a separate `poissons_ratio` judgment, which could
  disagree with the set's ν′.
- `mohr_coulomb_set()`: E′ by `select()` on these sources; ν′ by its selection. The blank "wave 5" reason goes.
  🟡 A note when ν′ ≥ 0.35 (PLAXIS needs ν′ < 0.35 for undrained (A)/(B), sheet 08 §5.4 [V]), not a warning or an
  error, since the set isn't one program's.
- **P20**, 🟡 `ht.plot.modulus_profile()`: E′ against depth per geology unit, one marker per source and conversion,
  the selected line where there is a selection. Promoted from the README row to `docs/plots/P20-*.md` in the spec
  step, with acceptance criteria, PNGs and a site page. 🟡 Built on P01 (`marker_by="conversion_name"`) and
  `SelectionResult.profile()` rather than new drawing code.
- Sheet 08's site page: the methods table loses "later" for the conversion, and its example selects E′ and ν′.

### Out of scope
- **Eu from s_u (Duncan & Buchignani 1976).** Sheet 08 §5.2 has it [U], from "the commonly reproduced table, not
  checked against the source"; neither it nor USACE EM 1110-1-1904 Fig. D-2 is in hand. 🟡 Deferred to a TODO with
  the trigger "when either source is in hand", per (b) decision 1.
- **Eu in the Mohr–Coulomb set** (undrained (C) analyses): the set is Vermeer & de Borst's five. Eu per unit can be
  selected on its own with `select()`; a set with it waits for a need.
- **Eur and unloading problems** (TODO #80), **E increasing with depth** (PLAXIS's E_inc; a constant per unit here),
  **ν′ from K0** (M20 a), **E from Vs** (M26), **in situ moduli** (M25 c adds them to P20).
- **The HS set** (M23 d).

### SPEC sections touched
- SPEC §4: one bullet for the conversion, as for the shear box φ′ conversion.
- SPEC §5 and `docs/analysis/statistics.md` §6–7: E′ and ν′ in the Mohr–Coulomb set; `select()`'s "no source"
  example list loses E′.
- SPEC §10.3 and `columns.yaml`: `conversion_name` values and any input columns, names checked against the registry.
- `docs/analysis/stiffness.md`: a section for the conversion. `docs/analysis/judgments.md` §5.9 if ν′'s use by the
  conversion needs saying there.
- `docs/plots/P20-*.md` (new), `docs/plots/README.md`; site pages for sheet 08 and P20; the parameter index (stage B
  and D for 08).
- No ingest change, no new quantity kind.

### Open for the intent review
Draft of 2026-11-26, not yet reviewed or committed; no branch yet. Answers become `### Decisions (intent review, …)`.
1. **Split?** Proposed: (c1) the conversion and E′, ν′ in the set; (c2) P20, which brings its own plot spec, PNGs and
   site page.
2. **ν′ for the conversion:** from the `drained_poissons_ratio` selection (proposed, so the conversion and the set
   can't disagree), or a separate judgment.
3. **Eoed → E′:** at the increment spanning σ′v0 only, or every loading increment with its stress.
4. **UU and unconfined Eu:** left out with a reason (disturbed, low), or converted like CU.
5. **ν′ ≥ 0.35:** a note in the set (proposed), a warning, or nothing.
6. **Eu from s_u:** deferred to a TODO (proposed), or fetch USACE EM 1110-1-1904 (public) in the spec step and read
   Fig. D-2, a chart.
