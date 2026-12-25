# Orbital Symplectic Diagnostics: Velocity Verlet vs. RK4

A reproducible computational study comparing **Velocity Verlet** (symplectic, time-reversible) and **RK4** across a 2-body calibration case, a 3-body trajectory comparison, and a `(dt, perturb_v)` divergence scan (`t_max = 80.0`).

## Key Findings

- **2-body baseline (`e = 0.6, dt = 0.05`):** Velocity Verlet reduces final relative energy error (`3.613e-05` vs. `3.226e-03`) and preserves $L_z$ near machine precision (`5.964e-15` vs. `3.606e-04`), while exhibiting apsidal precession at coarse step size.
- **3-body divergence scan (`t_max = 80.0`):** the largest separation occurs at `dt = 0.04, perturb_v = 0.0` (`||r_RK4 - r_Verlet|| = 4153.27`), followed by `dt = 0.08, perturb_v = 0.0` (`1258.78`).
- **Stability caveat:** symplecticity does not guarantee bounded energy under fixed coarse steps during strong 3-body encounters—at `dt = 0.04, perturb_v = 0.0`, Verlet reaches `max_r = 3694.89` with `|dE/E0| = 0.196` (vs. `rk4_max_r = 528.92`, `|dE/E0| = 0.00358`), while still conserving $L_z$ to `7.01e-16`.

## Repository Contents

- `orbital_diagnostics.ipynb` — Google Colab notebook with 2-body checks, 3-body trajectories, and the `(dt, perturb_v)` scan.
- `orbital_diagnostics_scan.csv` — Exported grid metrics for trajectory separation, peak radii, and invariant drift.

## Limitations

Fixed-step integrators without adaptive regularization or softening tuning are sensitive to close-approach step limits; results reflect the tested `float64` grid rather than a full Poincaré/Lyapunov classification.
