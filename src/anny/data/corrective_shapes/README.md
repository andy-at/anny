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

> NOTE: the current file is a SYNTHETIC PLACEHOLDER (small random offsets on the body
> subset) used to validate the loading path. Replace it with the real PCA export.
