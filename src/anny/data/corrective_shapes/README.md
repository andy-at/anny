# Corrective shapes

`corrective_shapes.pt` holds SMPL-fit residual corrective blendshapes, enabled via
`corrective_shapes=True` on `create_fullbody_model` / `create_model`. Each corrective
is registered as a local change (`corrective_<k>`), expanding the local-change knob
count by the number of correctives.

Format (`torch.save` dict):
- `blendshapes`: float tensor `[K, V, 3]` — per-vertex offsets in the model's final
  vertex space (scattered to the full mesh; zero off the supervised body subset).
- `labels`: list of `K` strings, the local-change label per corrective.

`V` must match the mesh vertex count of the topology/rig it is loaded into
(`default-noeyes-notongue` + `remove_unattached_vertices=True` → 13348).

## Current artifact

10 uncentered PCA components of the SMPL-fit residual from the 10k warm/canonical
fit cohort, scattered to the full 13348-vertex mesh (zero off the 3908-vertex
supervised body subset). Uncentered, so the mean correction is absorbed into the
components (PC0 ≈ 73% of variance) — no separate mean term is applied. Source:
`fit_10k_warm_canonical/corrective_shapes_full_uncentered.npz`.
