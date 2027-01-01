# Blender Cookbook — generate reproducible 3D assets for browser and engine games

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **Blender cookbook** for game assets: modeling, scripting, materials, and render/export pipelines. Patterns are written for game developers preparing art in Blender for real-time games: low-poly models, baked textures, and exports that load cleanly in an engine or web client. It is intended for game developers and artists building game-ready assets. Validate each pattern against your own game, Blender version, and operating environment before adopting it.

## Purpose and scope

A staged Blender cookbook for game-asset creation. The current first pattern generates one lantern GLB and has Python source-contract tests; the tests do not launch Blender or validate the rendered/exported asset. Patterns 02–04 remain planned.

## Status

**Status:** Active, public — first procedural asset generator implemented. Source-contract tests do not execute Blender; each generated asset still requires an engine-backed smoke test and visual review.

**What this repository is:** Blender patterns — modeling, scripting, materials, and render/export pipelines for game assets.

**What it contributes:** Part of the ZQM Labs game-development portfolio, and a sibling to the ZQM Computing geospatial cookbook series.

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Game developers and artists building game-ready assets in Blender for real-time and web games.

## Prerequisites

- Blender 5.2.3 LTS (as of Oct 2026; verify the current version before use) (fleet-verified on Node-1; version pinned per pattern at fill time)
- A game engine or web client that can load the exported asset formats
- Synthetic reference art for the examples

## Quickstart

Requires Blender for generation and Python 3.12+ for source-contract tests:

```sh
cd examples/01-first-game-asset
blender --background --python create_lantern.py -- --output ./build/zqm-lantern.glb
python -m unittest discover -s tests -v
```

The script deletes existing objects in its active scene, so use the background command or a disposable project. The automated tests do not launch Blender.

## Guides

- [GLB export and validation](docs/glb-export-and-validation.md) — scale, axes, and origin; materials and budgets; and the validation sequence from source tests to in-engine review.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | `01-first-game-asset` | Implemented generator | Procedural low-poly lantern, named materials/components, and GLB export settings |
| 02 | `02-scripting-pipeline` | Planned | Blender Python scripting: batch operations and asset preparation without manual repetition |
| 03 | `03-materials-textures` | Planned | Materials and texture baking for real-time game rendering |
| 04 | `04-render-export` | Planned | Rendering turntables and sprites, and exporting assets for engine and web delivery |

## Repository layout

```text
blender-cookbook/
├── .github/workflows/examples.yml
├── examples/01-first-game-asset/
│   ├── create_lantern.py
│   ├── README.md
│   └── tests/test_asset_script_contract.py
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: first game asset (01), then scripting pipeline (02)
- Second pass: materials and textures (03) and render/export (04)

## Validation

The examples workflow uses Python 3.12 to compile the generator and run source-contract tests. It does not launch Blender, render the scene, inspect the generated GLB in an engine, or validate materials, UVs, animation, scale, or visual quality. The documented generator deletes existing objects in its active scene; use the background command or a disposable project. A passing source test is not an asset-review result.

## Coordinate reference systems and spatial semantics

Not applicable to the documented scope: this repository provides creative-application workflows and asset-authoring patterns, not a geospatial data-processing contract. Any spatial coordinates embedded in a game or asset format require their own documented reference and axis conventions.

## Data provenance and licensing

The first pattern creates a generated lantern asset without external art inputs. For future models, textures, HDRIs, fonts, and reference images, record source, license, attribution, and modifications. Do not commit proprietary assets or unlicensed reference material. Repository code is MIT-licensed; Blender and third-party assets retain their own terms.

## Performance and operational limits

No Blender render-time, polygon-count, texture-memory, file-size, or target-device performance benchmark is established. The current pattern tests source contracts only. Profile exported assets in the intended engine and on representative hardware before claiming performance or production suitability.

## Security

The generator deletes objects in its active scene, so run it in a disposable project or controlled background session. Treat imported blend files, scripts, textures, and external references as untrusted; inspect them before opening or executing embedded scripts. Do not place secrets or private asset paths in project files or logs.

## Relationships

- **2D art source:** [Krita cookbook](https://github.com/ZQM-Labs/krita-cookbook) covers sprite/source-art patterns; it is a separate pipeline.
- **Map authoring:** [Tiled cookbook](https://github.com/ZQM-Labs/tiled-cookbook) documents structured game maps; no automated Blender-to-Tiled flow is provided.
- **Game runtime:** [Godot cookbook](https://github.com/ZQM-Labs/godot-cookbook) and [Phaser cookbook](https://github.com/ZQM-Labs/phaser-cookbook) document separate runtime targets; asset import must be verified per engine.

## Maintenance

Maintained independently by ZQM Labs. The source-contract workflow uses Python 3.12 and does not pin or launch a Blender executable. The first generator requires Blender on the operator's host. Recheck command-line arguments and export compatibility against the exact Blender and target-engine versions before adding patterns.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE).


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
