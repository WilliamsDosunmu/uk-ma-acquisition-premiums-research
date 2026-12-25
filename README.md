# Determinants of Acquisition Premiums in UK Public Company Takeovers (2015–2025)

An empirical research project investigating which observable deal, bidder and target characteristics are associated with acquisition premiums in UK public-company takeovers.

**Status:** Research scaffold only. No dataset or empirical findings have been produced.

## Research questions
1. Which deal and target characteristics are associated with variation in announced acquisition premiums?
2. Do premiums differ across transaction types, sectors or market conditions?
3. How sensitive are results to premium measurement windows and sample-selection rules?

## Candidate variables
Potential factors include deal value, target size, payment method, bidder type, cross-border status, sector, competing bids, target performance and market volatility. Final inclusion depends on reliable data availability.

## Empirical workflow
1. Define sample inclusion/exclusion criteria and announcement period.
2. Specify the unaffected share-price reference point for premium calculation.
3. Build a source register and variable dictionary.
4. Conduct descriptive statistics and missingness analysis.
5. Estimate transparent baseline regressions and robustness specifications.
6. Discuss selection bias, endogeneity, measurement error and limitations.

## Structure
`data/` data documentation; `notebooks/` analysis; `src/` reusable functions; `paper/` manuscript; `docs/` research design; `outputs/` tables and figures.

## Setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Use data only where access and redistribution terms permit. Do not commit paid-terminal extracts or copyrighted datasets. This is observational research; association is not causation without a defensible identification strategy.
