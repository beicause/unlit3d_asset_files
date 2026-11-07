# unlit3d_asset_files

Snapshot images for the `unlit_wgpu` and `unlit3d` GPU integration tests, and
for the `unlit3d_examples` scenes. The `assets` directory holds the glTF
documents the glTF scene loads.

Referenced from the main repository as `tests/snapshots` (a submodule symlinked
into place) and as the example's default `--snapshot-dir`, and compared with the
SSIMULACRA2 perceptual metric.

## Draco fixtures

`assets/flower-draco.glb` is 3DGarden's `flower-01` in the `red` colourway,
downloaded with `KHR_draco_mesh_compression` still applied.
`assets/flower-plain.glb` is the same document decoded with
`@gltf-transform/cli`; the tests compare the engine's own Draco decode against
its ordinary accessor reader. Both files are covered by the
[3DGarden licence](https://www.3dgarden.app/licence): free for personal and
commercial use, including shipping them inside a game, provided the files
themselves are never sold. Credit is not required.
