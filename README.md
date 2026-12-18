# NumAnal

Three homework projects from the numerical analysis course **LINMA2171** (UCLouvain), written in
Python with NumPy and Matplotlib. Each one is a Jupyter notebook that implements a method and
examines how it behaves.

| Folder | Topic | What the notebook does |
|---|---|---|
| `hw1/` | Polynomial interpolation | Lagrange interpolation on equispaced and Chebyshev points, and the Lebesgue function and constant that measure how good a set of points is |
| `hw2/` | Rational interpolation | The Runge phenomenon, Floater-Hormann interpolation, and the AAA algorithm, with barycentric rational interpolation |
| `hw3/` | Curve fitting | LSPIA (least-squares progressive iterative approximation) for regression splines, fitted to the curve in `cur_data` |

The figures saved next to the notebooks (`*.png`) are the plots produced by them.

## Relationship to ds_utils

The reusable parts of this work were later rewritten as the `num_analysis` package of
[ds_utils](https://github.com/Breno-st/ds_utils). This repository keeps the original notebooks.

## Notes

- The course statements, the papers and the book used as references are not included.
- Parts of the `hw2` notebook are adapted from baryrat, see `THIRD_PARTY_NOTICES.md`.
- Student work, not maintained.

## Licence

MIT, see `LICENSE`. The adapted baryrat code keeps its own BSD 2-Clause licence.
