# SBND effective detector boundary, `sbnd-effective-boundary-d50-v1.json`

The measured surface where reconstructed charge stops in SBND (the "effective boundary"), with no
space-charge correction. The Wire-Cell cosmic taggers can test it in place of the
`BoxFiducial:sbnd_pr_fv` box. ai-helper issue 50.

Consumer: wire-cell-toolkit `cfg/pgrapher/experiment/sbnd/curved_fiducial_profiles.jsonnet`, which
imports this file. Jsonnet reads it only when a measured profile is used (`clus.jsonnet` `pr()`
with `curved_fv=true` and `curved_fv_profile` one of `d50`, `d50_data`, `d50_mc`,
`d50_intersect`). The file is plain JSON (not bzip2) because Jsonnet imports it.

## Layout

```
{ "about": "...",
  "<surface>": { "<frame>": { x, y, z, xm, xp, ym, yp, zm, zp } } }
```

- `<surface>`: `d50_data` (the data surface), `d50_mc` (the MC surface), `d50_intersect` (their
  intersection).
- `<frame>`: `data` (`x_t0cor, y_cor, z_cor`: what the taggers test in a data job) or `sim`
  (`x_t0cor, y, z`: what they test in an MC job). All lengths in cm.
- `x` (40), `y` (40), `z` (50): the knots, ascending, 10 cm apart. `x` spans both TPCs (East,
  TPC0, at x < 0).
- `ym`, `yp` [nz][nx]: y of the low / high y wall at (z knot, x knot).
- `zm`, `zp` [ny][nx]: z of the upstream / downstream wall at (y knot, x knot).
- `xm`, `xp` [nz][ny]: x of the East / West anode wall at (z knot, y knot).

The consumer names one more profile, `d50` = `d50_data.data` for data jobs and `d50_mc.sim` for
MC jobs (each surface in its own frame).

## Frames

The data frame is the MC frame with each TPC moved by its position offset (dy, dz): East
(-0.11, +0.67) cm, West (+0.11, -0.67) cm. A surface used in the other frame (`d50_data.sim`,
`d50_mc.data`) is moved by this offset, each TPC rigidly, and sampled again at the same knots.

## How the surfaces were measured

- **Points:** all 3D space points of the clusters that are matched to a flash with lm_flag = 0, have
  >= 50 points and a bounding-box diagonal >= 30 cm, and have < 2 % of their points outside the
  drift range of their TPC. For the anode faces: only clusters with T0 >= -175 us (the anode end of
  the drift is in the readout window).
- **Edge:** for each 10 cm x 10 cm cell of a face, the profile along the normal in 0.6 cm bins,
  divided by its plateau (mean 12 to 25 cm inside the wall). The edge is the first 50 % crossing
  from the outside. A cell is used if its two half samples agree within 1 cm; else its 20 cm
  parent cell; else the cells around it. No smoothing. No cushion.
- **Data surface:** SBND beam-off data (InTime-Run1), WCLocal fg1 beam-off-train (odd runs
  18253-18591), WCT step-1 `qlpctree`: 27,073 events, 231,038 clusters, 802,081,837 space points.
- **MC surface:** SBND Gen2 BNB CV MC with CORSIKA cosmics (SAM `..._CV_v10_14_02_03`), FNAL fg1
  mc-cv, pairs 0-1999 of `pairs-mc-cv.tsv`, WCT step-1 `qlpctree`: 26,528 events, 227,074 clusters,
  738,979,281 space points.
- **Intersection:** at every knot, the inner of the two walls (the larger low wall, the smaller high
  wall), in each frame.

Inset of each face, cm inward from the nominal walls (z = 0 / 501, y = -200 / +200,
|x| = 202.05), own frame, mean / min / max:

| face | data | MC |
|---|---|---|
| upstream z | 0.62 / -0.80 / 5.20 | 1.65 / -0.33 / 4.92 |
| downstream z | 0.75 / -0.69 / 10.40 | 1.51 / -0.29 / 4.87 |
| low y | 1.37 / 0.39 / 4.67 | 0.40 / 0.02 / 1.69 |
| high y | 0.44 / -0.19 / 5.65 | 0.35 / -0.22 / 3.73 |
| East anode | 0.43 / -0.24 / 2.62 | 0.76 / -0.21 / 3.13 |
| West anode | 0.46 / -0.19 / 1.77 | 0.69 / -0.02 / 3.51 |

Made with `make_boundary_3d.py wcdata <data outdir> <MC outdir> sbnd-effective-boundary-d50-v1.json`
of the `sbnd-boundary-edgefit` analysis. The method, the checks, and the tagger results are in
wire-cell-toolkit
`cfg/pgrapher/experiment/sbnd/docs/effective-boundary.md`.
