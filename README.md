# A Formally Verified Proof that the Metric Dimension of the Hamming Graph $H(4,6)$ is $10$

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24770116.svg)](https://doi.org/10.5281/zenodo.24770116)
[![License: CC BY 4.0 / MIT](https://img.shields.io/badge/License-CC%20BY%204.0%20%2F%20MIT-blue.svg)](LICENSE)
[![Lean 4](https://img.shields.io/badge/Lean-v4.33.1-blueviolet.svg)](lean/lean-toolchain)
[![Kernel Axioms](https://img.shields.io/badge/Axioms-Standard%20Only-brightgreen.svg)](reports/lean_check_verdict.json)

**Authors:** `litangking` ([ORCID 0009-0004-8721-354X](https://orcid.org/0009-0004-8721-354X), corresponding: `dinglitangking@gmail.com`), `yv bian` ([ORCID 0009-0002-6149-1264](https://orcid.org/0009-0002-6149-1264)), `hanhai bei` ([ORCID 0009-0002-3372-995X](https://orcid.org/0009-0002-3372-995X)), `freeman` ([ORCID 0009-0004-0913-7297](https://orcid.org/0009-0004-0913-7297)), `12gg` ([ORCID 0009-0001-2046-7703](https://orcid.org/0009-0001-2046-7703)), `YAN SANG` ([ORCID 0009-0001-8935-8572](https://orcid.org/0009-0001-8935-8572)), `JKLORI` ([ORCID 0009-0003-8860-3972](https://orcid.org/0009-0003-8860-3972))  
**Affiliation:** 理塘学术俱乐部  
**Preprint PDF:** [`paper/main.pdf`](paper/main.pdf)  
**Problem Reference:** [MathOverflow Question 514640](https://mathoverflow.net/questions/514640) (statement formalized in Lean 4 by `@joce` as `OMA.S_mo_514640.main`, PR #124876)

## Main Result

We prove that the exact metric dimension of the four-dimensional senary Hamming graph $H(4,6) = K_6^{\square 4}$ is:

$$\dim(H(4,6)) = 10.$$

- **Upper Bound ($\dim \le 10$):** Explicit inclusion-minimal $10$-word resolving set $W_{10} \subset \{0,1,2,3,4,5\}^4$ (which also forms a distance-$3$ code), certified injective on all $6^4 = 1{,}296$ vertices via a depth-$11$ balanced BST inside the Lean 4 kernel (`MO514640.exists_ten_resolving`).
- **Lower Bound ($\dim \ge 10$):** Base-$5$ fiber linearization + a **Special-Fiber Acyclicity Theorem** (`MO514640.no_closed_cycle`) + $S_4 \times S_9$ canonicalization collapsing all $6^{36} \approx 1.03 \times 10^{28}$ candidate $9$-tuples to **275 canonical acyclic profiles**, refuted by a **7,066-token** row-symmetry-reduced MRV certificate checked strictly via `decide` (`MO514640.no_nine_resolving`).
- **Kernel Hygiene:** 3,720 lines, 155 lemmas/theorems, zero `sorry`, zero `axiom`, zero `native_decide`; axioms strictly within `[propext, Classical.choice, Quot.sound]` (`reports/lean_check_verdict.json`).

## Independent Reproduction (< 1 second)

```bash
# 1. Independently verify W_10 (839,160 pairs) and replay all 275 profiles / 7,066 tokens (Python 3 stdlib only, ~0.2s)
python3 scripts/01_verify_independent.py lean/mo-514640.lean reports/verification_report.json

# 2. Run automated Claim-Evidence, Lean-Traceability, and Zenodo 100-point Readiness Audit
python3 scripts/03_review_harness.py .

# 3. Recompile paper/main.pdf from LaTeX source (requires tectonic)
python3 scripts/04_build_paper.py paper/main.tex
```

### Lean 4 Kernel Verification

```bash
cd lean
lake exe cache get
lake build OMAStatements.S_mo_514640
lake env lean mo-514640.lean
```

## Zenodo DOI Publication

This repository is Zenodo-ready (`100/100` on metadata, structure, reproducibility, and content checks):
- **Option A (1-Click GitHub↔Zenodo Sync):** Toggle `h1neolzr7f/hamming-h46-metric-dimension` ON at `https://zenodo.org/account/settings/github/` and publish a GitHub Release to auto-mint a permanent Zenodo DOI using `.zenodo.json`.
- **Option B (1-Command REST API):** Export a Zenodo personal access token (`deposit:write`, `deposit:actions`) and run:
  ```bash
  ZENODO_TOKEN="<your_token>" python3 scripts/05_publish_zenodo.py --pdf paper/main.pdf --extra lean/mo-514640.lean reports/lean_check_verdict.json reports/verification_report.json --publish
  ```

## Repository Layout

| Path | Description |
|---|---|
| `paper/main.pdf`, `paper/main.tex`, `paper/refs.bib` | Publication-grade 9-page preprint PDF & LaTeX/BibTeX source |
| `lean/mo-514640.lean`, `lean/OMAStatements/S_mo_514640.lean` | Self-contained Lean 4.33.1 proof & statement |
| `scripts/01_verify_independent.py` | Independent stdlib-only Python verifier (0.20s) |
| `scripts/02_audit_prior_art.py` | Primary-source Zenodo / arXiv / OpenAlex / Left-to-Solve auditor |
| `scripts/03_review_harness.py` | Automated Claim-Evidence, Traceability, & Zenodo-readiness harness |
| `scripts/04_build_paper.py` | Tectonic LaTeX build + log QA |
| `scripts/05_publish_zenodo.py` | Zenodo REST API deposition & DOI publisher |
| `reports/` | Machine-stamped Lean verdict, independent replay, prior-art, & review reports |
