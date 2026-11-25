# agent-roi 4.0.0

First release of the ROI calculator for agentic automation.

## What it calculates

An open calculator: pick a storefront or enter your own figures and get the money in
roubles. The engine is `docs/calc.js` — dependency-free JavaScript that runs in the
browser and in Node — and the data lives in separate files (`docs/companies.js`,
`docs/readiness-companies.js`, `docs/readiness-data.js`) so that editing the data
cannot break the formula.

For every storefront the engine computes:

- `demand` — the whole demand that arrives from AI agents: public revenue times the
  agent demand share;
- `lost` — the part that goes to competitors because the catalogue is not ready for
  agents: demand times the unreadable share;
- `captured` — the part already received: demand times one minus the unreadable share;
- `paybackMonths` — how many months the pilot pays back: the pilot cost divided by a
  twelfth of the monthly loss.

The unreadable share is not an estimate — it is the measurement from
[readiness-probe](https://github.com/Balanov/readiness-probe), the same numbers the page
shows in its heatmap. The assumptions are exposed rather than hidden: the agent demand
share defaults to 1% and is shown as a range from 0.5% to 4%, the pilot costs 1.5 to 3
million ₽, and every input is visible and editable. A storefront that could not be
measured carries a null unreadable share — no loss is invented for it, and no demand is
lost either.

## What the proof shows

- `tests/test_formula.py` — 13 tests over the formula: zero turnover and zero share give
  zero, a closed storefront loses everything, a ready storefront loses nothing, a
  half-ready storefront loses exactly half, lost plus captured equals demand,
  monotonicity in turnover, in agent share and in unreadable share, payback months, no
  payback when nothing is lost, an unmeasured storefront counts as no loss, and a final
  test that the browser engine and the Python reference implementation compute
  identically.
- `tests/check_dataset.js` — the dataset check: every company has all fields; a
  disclosed revenue or support volume has a link; an undisclosed one explains why; an
  estimate carries its derivation; no duplicate ids; every storefront in the corpus
  exists in the measurement; every storefront with money has a public revenue source.
  The current dataset holds 18 companies — 13 with disclosed revenue, 10 with disclosed
  support volume — and the measurement covers 21 storefronts plus 7 control storefronts.
- `tools/hh_signals.py` — collects public support-volume signals from open hh.ru pages,
  without authorization.

Because the engine is a pure function, the Python reference can be compared against what
the browser actually computes, and CI does exactly that.

## Known boundaries

- The calculation never promises a sum as a fact: every number is the formula applied to
  concrete inputs, and all inputs are visible and editable.
- It does not measure conversion and does not model the behaviour of a specific
  assistant.
- Publicly disclosed support volume exists for only part of the dataset; for the rest the
  input comes from the requester's own headcount.
- Where a company does not disclose its revenue, the page says so instead of substituting
  a plausible estimate.

MIT.
