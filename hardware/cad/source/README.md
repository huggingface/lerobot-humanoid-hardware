# CAD Source

Canonical CAD is maintained in Onshape:
- https://cad.onshape.com/documents/c50ca6451b249995da2748a6/w/1c8d85dce02ac2f25df553af/e/6705fa9af859d8c94f1592fd

Reference IDs:
- document: `c50ca6451b249995da2748a6`
- workspace: `1c8d85dce02ac2f25df553af`
- default element: `6705fa9af859d8c94f1592fd`

Current repo scope:
- biped platform only

CAD organization for this repo:
- `biped_platform/left_leg/`
- `biped_platform/right_leg/`
- `biped_platform/torso/`

Export policy:
1. Keep Onshape as source of truth.
2. Export `STL` for manufacturing where needed.
3. Include date/revision in exported filenames.
4. Update BOM and docs in the same commit.
