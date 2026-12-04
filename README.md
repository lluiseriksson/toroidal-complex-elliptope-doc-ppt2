# Rank-Stratified Toroidal-Core Radii of the Complex Elliptope, Exact 2D SIC-POVM Extremality, and Sharpened PPT² Certificates for Diagonal Orthogonal Covariant Quantum Channels

**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden; `editor@airr.science`)

## Overview
This repository accompanies the manuscript establishing four self-contained theorems connecting the convex geometry of the complex elliptope $\mathcal{E}_d^{\mathbb{C}}$, the toroidal correlation polytope $\mathcal{T}_d = \operatorname{conv}\{u u^* : u \in \mathbb{T}^d\}$, 2D SIC-POVM / Bloch-sphere minimax geometry, and Christandl's $\mathrm{PPT}^2$ conjecture for Diagonal Orthogonal Covariant (DOC) quantum channels:

1. **Theorem 3.2 (Universal Rank-$r$ Phase-Splitting & Sublinear $\lfloor\sqrt{d}\rfloor$ Toroidal-Core Bound):** Every rank-$r$ correlation matrix $M = V^*V \in \mathcal{E}_d^{\mathbb{C}}$ satisfies $(1 - \frac{1}{r\mu(V,U)})I_d + \frac{1}{r\mu(V,U)}M \in \mathcal{T}_d$; combined with a self-contained proof of Li–Tam's extreme-point rank bound ($r^2 \le d$), $K_G^{\mathbb{C},\mathrm{Herm}}(d) \le \lfloor\sqrt{d}\rfloor$ for all $d \ge 2$ (exact $1$ for $d \le 3$, $\le 2$ for $4 \le d \le 8$).
2. **Theorem 4.1 (Bloch-Sphere Cap-Covering & Two-Circle Bound $K_G^{\mathbb{C},\mathrm{Herm}}(4) \le 1 + \frac{1}{\sqrt{2}}$):** Proves $K_G^{\mathbb{C},\mathrm{Herm}}(d) \le 2 - \frac{1}{d}$ for $4 \le d \le 8$, the exact calculus-free two-circle identity $\frac{1}{2(1-t^2)} + \frac{1-t}{1+t} - 1 = \frac{(2t-1)^2}{2(1-t^2)} \ge 0$ yielding $K_G^{\mathbb{C},\mathrm{Herm}}(4) \le 1 + \frac{1}{\sqrt{2}} \approx 1.7071$, and the hexagonal-bipyramid minimax lower bound $c_*(4) \ge \sqrt{3/7}$.
3. **Theorem 5.1 (Exact 2D SIC-POVM Toroidal-Core Radius $\tau_{\mathbb{C}}(M_{\mathrm{SIC}}) = \frac{\sqrt{3}}{2}$):** Establishes $K_G^{\mathbb{C},\mathrm{Herm}}(d) \ge \frac{2}{\sqrt{3}} \approx 1.1547$ for all $d \ge 4$ via an explicit 4-atom $\{\pm 1, \pm i\}^4$ decomposition and a calculus-free 3-point DFT + square-completion dual witness proof.
4. **Theorem 6.2 (Pair-Peeled Rank-Stratified Toroidal-Core $\mathrm{PPT}^2$ Certificates for DOC Channels):** Cuts Márquez González's (`arXiv:2609.32979`) universal $d=4$ mixing coefficient from $4$ to $2+\sqrt{2} \approx 3.4142$ (and to sublinear $2\lfloor\sqrt{d}\rfloor$ for all $d \ge 2$, and down to $2-\theta$ for rank-1 / unbiased coherence), strictly expanding the certified $d=4$ continuous bistochastic $\mathrm{PPT}^2$ regime and closing $[0,1]$ with zero gap for rank-1 / unbiased coherence across all $d \ge 2$.

## Verification Pipeline

### Layer 1 — Standalone Lean 4.36.0 (`0 sorry`, standard core axioms only)
```bash
lean -DwarningAsError=true -o lean/ToroidalElliptopeDOC.olean lean/ToroidalElliptopeDOC.lean
LEAN_PATH=lean lean -DwarningAsError=true lean/AuditAxioms.lean
```
(`#print axioms` is Lean 4's executable kernel audit command.)

### Layer 2 — AST-Audited Zero-Float SymPy (`ZERO_FLOAT_AST_CLEAN`)
```bash
python scripts/verify_toroidal_doc_ppt2.py
pytest -v
```

### Layer 4 — Exploratory Numerical Diagnostics (Figure 1 data, never cited as proof)
```bash
python scripts/exploratory_toroidal_probes.py
```

## Licensing
- Manuscript (`paper/main.tex`, `paper/main.pdf`): `CC-BY-4.0`.
- Code & Lean 4 formalization (`lean/`, `scripts/`, `tests/`): `MIT`.
