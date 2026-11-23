# HelioProbe — Architecture, Modules & Validation

**Version**: `2.3.0`  
**Repository**: `crvscience-helioprobe`

## Source Modules (`src/`)
- `src/astrodynamics_lab.rs`
- `src/catalog.rs`
- `src/gamification.rs`
- `src/gui.rs`
- `src/icon.rs`
- `src/l2_comets.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/physics.rs`
- `src/probes.rs`
- `src/public_data.rs`
- `src/renderer_3d.rs`
- `src/surface_ops.rs`
- `src/tech_tree.rs`

## Test Suites (`tests/`)
- `tests/simulation_tests.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/helioprobe-3d-solar-system-l2.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
