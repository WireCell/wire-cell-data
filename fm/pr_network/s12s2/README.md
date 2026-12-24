# Pattern-recognition network S12, seed 2 (TorchScript)

A graph/point network that labels the 3D points of an event and gives each point the numbers from which the toolkit cuts the points into
pieces, each piece a part of one particle. One network for five detectors: ProtoDUNE-HD, ProtoDUNE-VD, SBND, FD-HD (1x2x6), FD-VD (1x8x14).

Used by the toolkit component `ClusteringMlpr` (package clus) through `TorchTensorSetService`; settings in `cfg/pgrapher/common/mlpr.jsonnet`,
description in `clus/docs/external_graph_network.md` of wire-cell-toolkit (branch `mlpr-port-abc` at the time of writing).

| file | content |
|---|---|
| `e1.ts` | the network, 14.4 million parameters, float32, libtorch 2.8, CPU and CUDA |
| `pairs.json` | the small network that scores the links between points: three layers, 131-64-64-1, run by the toolkit in double precision |
| `SHA256SUMS` | checksums |

**The two files belong together.** Never combine files of different trainings.

## Input and output of `e1.ts`

Input: two float32 tensors, n x 19 and n x 3.

- n x 19: x, y, z (m, centred on the event's median), four charges (total, U, V, W), three charge errors, three dead-plane flags, drift
  direction, five detector flags in the order ProtoDUNE-HD, ProtoDUNE-VD, SBND, FD-HD, FD-VD
- n x 3: x, y, z again

How the columns are scaled is part of the training; `MlprInput` in the toolkit makes them. Positions in mm give wrong results without an error.

Output: four float32 tensors.

| shape | content |
|---|---|
| n x 7 | classes: ghost, track, stub, shower, blip, Michel, delta |
| n x 8 | embedding |
| n x 2 | key point (a track end or a vertex): score and distance |
| n x 32 | the numbers for `pairs.json` |

## Training

600,000 steps on 399,287 simulated events of the five detectors. Checkpoint `last.pt`, sha256 starting 3769dcc3.

**ProtoDUNE and SBND events were imaged with the learned ghost removal** of `../../{protodunehd,protodunevd,sbnd}/deghost_w9ft`, with stricter
keep values than those folders' `levels.json`; they are in `images` of `mlpr.jsonnet`. With other images the network calls many good points ghosts.

`e1.ts` is the exported file 59b4a539... without its debug records (source positions). Parameters and code are the same. Checked on one
real event each of ProtoDUNE-HD, ProtoDUNE-VD and SBND (CPU): network output and pieces are byte for byte those of the exported file
(`pr_ml/docs/109_results/d109_freeze_S12_r3_add3_r2.md`, repository as below).

Write-up: wcp-porting-validation, `pr_ml/docs/109_results/d109_freeze_S12_r3.md`.
