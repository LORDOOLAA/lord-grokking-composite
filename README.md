# Does the capacity law of grokking survive composite moduli?

A pre-registered test of the Song and Ye capacity law on sixteen composite moduli under
multiplication, with the law's constants, the tolerance and the attribution rules fixed before any
composite run existed.

The answer is a boundary, not a confirmation. The law still says where a composite crosses over:
inverting it through the sixteen measured crossings recovers an effective information budget of 0.67
to 1.01 times the prime-calibrated value, mean 0.85 (SD 0.10), and read as the law's own error
expressed in bits that is an over-assignment of about 15 percent. Almost nothing else survives. The
two component laws do not reproduce, the onset prediction breaks three times in the same direction,
and the correlation between the crossing and the onset is the shared `L(n)` rather than any transfer
of information between them.

## What the paper claims

The capacity law predicts a grokking crossing from two timescales, a generalisation time falling with
parameter count and a memorisation time rising with stored bits. The source evidence is modular
arithmetic on primes. The question here is whether the prediction holds when the modulus is
composite.

The test is pre-registered. The law constants are the source paper's, nothing is fitted; the baseline
offset comes from four primes measured before the composite grid ran; the tolerance is fixed at
`tau = 0.176` dex, a factor of 1.5 in parameter count; and the attribution rules are fixed in the same
document. That document is `prereg/predictions.md` at commit `0f4af06`, and it predates the first
composite run.

## What it found

- **The crossing transfers, as a measurement.** Inverting the law through all sixteen crossings gives
  an effective budget of 0.67 to 1.01 times the prime-calibrated `n^2 log2(n+2)`, mean 0.85
  (SD 0.10). Read as the law's own error in bits, the law over-assigns the budget by about 15 percent,
  and fifteen of sixteen moduli sit below it. The count of moduli inside the tolerance is reported
  alongside, as a secondary summary, because it is a step function of where the tolerance is drawn.
- **A Chinese-remainder budget is excluded.** A budget that stored only the prime-power sub-tables
  would put the crossing 0.86 to 2.95 dex lower, at all fourteen moduli where the two budgets differ.
  No modulus is anywhere near that.
- **The law cannot be bent arbitrarily and still pass.** With `b = 0.50` and `K = 0.75 K_law` the
  largest composite residual is 0.313 dex at `n = 100`, inside the tolerance at only eleven of the
  sixteen, and the sixteen residuals span 0.383 dex against the 0.352 dex width of the tolerance
  window. That construction cannot hold everywhere, which is what makes the transfer a finding rather
  than a free parameter.

## What does not work

- **Neither component law reproduces**, on the composites or on our own primes. We read that as
  inconclusive rather than as a refutation.
- **The onset prediction breaks three times, always in the same direction**, and the size of the
  break depends on which estimator is used. Twelve of fifteen moduli sit inside the tolerance, which
  is weaker than the crossing result and is stated as such.
- **The crossing and the onset correlate (`rho = +0.861`) only through `L(n)`.** With `L(n)` removed
  from both, the residuals are unrelated (`p = 0.34`).
- **The apparent compression of the delay is an arithmetic identity.** The composite median of
  `-0.176` dex is the residual difference `0.213` plus the prime offset `-0.389`, a difference of
  offsets and not a duration.
- **The delay channel is not measurable under this recipe.** In a separate 44-cell diagnostic the
  parameter norm peaks at the first epoch in every run, prime and composite alike, so no contraction
  event exists here for a delay law to measure.
- **Neither `omega(n)` nor `z(n)` accounts for the residual variation** that is left at this sample
  size. The shortfall is one number with a per-modulus scatter, not a function of the arithmetic.

## The paper

[`paper/main.pdf`](paper/main.pdf) is the compiled paper, 27 pages. [`paper/main.tex`](paper/main.tex)
is the source. The abstract and the Discussion state the withdrawals explicitly; the earlier reading
of the delay as a mechanism is named and retracted where it is discussed.

## Reproduce

```sh
sh reproduce.sh
```

From a fresh clone this takes about seventy seconds on one laptop CPU and needs `python3` with
`numpy`, `matplotlib` and `scipy`, plus `pdflatex`. It rebuilds the cell statistics, the per-modulus
crossings and onsets with their bootstrap intervals, Figures 2 to 6, every table source except
Table 1, the effective information budget, the variance decomposition, the specification curve, and
then compiles the paper.

Two things are static and shipped: `paper/tab/t1.tex`, typeset by hand from numbers the scripts
print, and Figure 1, a drawing. The paper says the same in its Reproducibility section.

The reproduction has two tiers, and only the first is in this archive. Everything from the ledgers to
the figures, tables and PDF runs from `sh reproduce.sh`. The training runs that produced the ledgers
are not reproducible here: the driver needs a GPU and a checkout of the reference implementation, and
no checkpoints were kept.

## What is in here

| path | what it is |
|---|---|
| `prereg/` | `predictions.md`, the pre-registration (decision rules, tolerance, attribution rules, two-stage design) and `baseline.md`, the Stage A offsets fixed before any composite run |
| `data/ledger_stageB.jsonl` | the Stage B ledger, 4,345 lines, one JSON object per run |
| `data/ledger_stageA.jsonl` | the Stage A ledger (prime multiplication), the source of the baseline offsets |
| `data/ledger_stageD.jsonl` | the Stage D re-measurement ledger |
| `data/environment_stageA.jsonl` | hardware and library record for the Stage A runs |
| `pipeline/` | the code that produced the runs: `runner.py`, `law.py` (published constants, nothing fitted), `analyze.py`, `timing.py`, `verify_stageB.py`, `kaggle_driver.py` and the Kaggle notebook |
| `code/` | the analysis and the artefacts: `an_stageB.py`, `figdata.py`, `makefigs.py`, `fixfigs.py`, `mktables.py`, `sens.py`, `sens_cross.py`, `keff.py`, `levels.py`, `split_test.py`, `component_table.py`, and `speccurve/` for the specification curve |
| `paper/` | `main.tex`, `main.pdf`, the six figures (five as PDF and PNG, the specification curve as PNG), and the table sources |

## Data

One JSON object per run, appended when the run finished. Fields: `run_id`, `kind` (`task` or `rand`),
`n`, `op`, `dim` (width), `seed`, `max_epochs`, `rc`, `wall_s`, `params`, `n_train`, `finished_at`,
`status`, `epochs_run`, `e_train99`, `e_val98`, `e_val99`, `final_train`, `final_val`. Random-label
runs also carry `saturated` and `e_sat`.

The two epoch fields the analysis uses are `e_train99`, the first epoch at which training accuracy
reaches 0.99, and `e_val98`, the first epoch at which validation accuracy reaches 0.98. The per-seed
delay is their difference, floored at zero. A run whose validation accuracy never reaches 0.98 is
censored and carries no `e_val98`.

The ledger holds 4,345 lines. The paper analyses 4,310 of them; the 35 beyond that are failed
attempts that were re-run, kept for completeness and excluded from every analysis.

## What is not here

- Model checkpoints. The ledger carries the epoch-level summaries the analysis uses, not weights.
- Full per-epoch accuracy curves. The ledger records threshold epochs only. The 4,803 `trace.npz`
  files (39,617,906 bytes) are public in [LORDOOLAA/lord-threshold-invariance](https://github.com/LORDOOLAA/lord-threshold-invariance),
  under `traces/` at commit `b948b39`.
- The source paper's run databases, which are not public. This is a recipe-level reproduction, not an
  exact one; the paper says so and quantifies the gap on primes.
- The Stage B environment record. No environment file was archived for the Stage B runs. The only
  archived record is `data/environment_stageA.jsonl`, five entries covering Stage A and the A2
  top-width extension, and the paper uses it as the environment for the analysis because the re-run
  that replaced the five Kaggle moduli ran on the same laptop under it.

## Known artefacts

- 17 random-label runs hit the 5,000-epoch cap without saturating, all in the two lowest-capacity
  cells: `n = 125` at `d = 66` (nine of ten seeds) and `n = 130` at `d = 70` (eight of ten). They are
  excluded from memorisation means rather than assigned the cap.
- Two random-label runs at `n = 108` carry wall times inflated by a machine suspend. Their epoch and
  accuracy fields are normal and no quantity in the paper reads wall time.
- The onset estimator is grid-limited. Section 4.4 reports a post-hoc smooth estimator that removes
  the two extreme values; the pre-registered estimator stays primary.
- The crossing estimator is not grid-limited in the same way. Section 4.8 repeats the check for it: a
  smooth crossing moves a modulus by a median of 0.012 dex (maximum 0.039), against 0.265 dex
  (maximum 6.48) for the onset.

## Revision record

- The earlier headline was a count, twelve of sixteen moduli inside a tolerance. It is now a
  measurement, the effective information budget recovered by inverting the law, and the count
  survives only as a secondary summary.
- An earlier abstract claimed the law could be bent and still pass. The bending test now has a
  number: `b = 0.50` with `K = 0.75 K_law` holds at only eleven of sixteen. The claim is stated as a
  boundary rather than as a confirmation.
- Six numbers that disagreed with the analysis code were corrected, along with one table cell.
- The two robustness analyses in Sections 4.4 and 4.8 and the split test in Section 4.5 are post-hoc,
  run after the pre-registered analysis. The pre-registered estimators remain primary throughout.
- Formatting was brought into line with the journal's submission requirements.

## Licence

Two licences, split by material:

- **MIT** (`LICENSE`) for the code in `code/` and `pipeline/`.
- **CC BY 4.0** (`LICENSE-CC-BY-4.0`) for the manuscript, the figures, the table sources, the ledgers
  and the pre-registration.
