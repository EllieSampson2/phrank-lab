# Phrank Lab

A self-contained interactive teaching website for Stanford CS173A Topic 7.4 and Quiz 8. Open `index.html` in any modern browser. No dependencies or server required.

## Publish with GitHub Pages
1. Create a public repository named `phrank-lab` on GitHub.
2. Upload `index.html` and this README to the root of the repository and commit to `main`.
3. Open Settings > Pages. Under Build and deployment choose Deploy from a branch, `main`, `/ (root)`, then Save.
4. Open the URL shown in Pages (usually `https://YOUR-USERNAME.github.io/phrank-lab/`).

## Model
The single-parent toy ontology uses w(root)=0 and w(v)=log2(parent count / child count). Phrank sums each shared ancestor-closure node once. The supplied quiz defaults yield A=2 and B=15 bits; the incorrect per-finding sum for B is 21. The data are synthetic, not real HPO annotations. Editable counts enforce parent-child monotonicity but do not model actual gene sets. No multiple-parent DAG scoring or clinical diagnosis is implemented.

Source: CS173A Topic 7.4 slides 22–24 and Quiz 8, Fall 2026. Educational demo, not a clinical tool.
