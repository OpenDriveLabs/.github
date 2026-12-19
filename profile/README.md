# OpenDriveLabs

**Next-generation, FPS-independent open-source vehicle physics ecosystems for Roblox.**

[![OpenChassis Stable](https://img.shields.io/github/v/release/OpenDriveLabs/OpenChassis?label=OpenChassis&color=brightgreen)](https://github.com/OpenDriveLabs/OpenChassis/releases/latest)
[![Pre-release](https://img.shields.io/github/v/release/OpenDriveLabs/OpenChassis?include_prereleases&label=channel&color=orange)](https://github.com/OpenDriveLabs/OpenChassis/releases)
[![CI](https://github.com/OpenDriveLabs/OpenChassis/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/OpenDriveLabs/OpenChassis/actions/workflows/ci.yml)
[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-blue.svg)](https://github.com/OpenDriveLabs/OpenChassis/blob/main/LICENSE)

We engineer modular, mathematically grounded vehicle dynamics built with strict Luau (`--!strict`, `--!native`, `--!optimize 2`), headless **Lune** verification, **Umbilical 0.7.1**, and modern Roblox APIs (`Shapecast`, `UnreliableRemoteEvent` + `buffer`, **Input Action System**, **Audio API**).

## Repositories

| Project | Focus | Distribution |
|---|---|---|
| [**OpenChassis**](https://github.com/OpenDriveLabs/OpenChassis) | FPS-independent Simcade → GTA VI–grade vehicle physics & plugin platform | Plug-and-play `OpenChassis-Kit.rbxm`, `OpenChassis.rbxm`, `OpenChassis-Demo.rbxl`, `pesde` |
| **OpenMoto** *(Planned)* | Lean-angle, camber & counter-steering motorcycle physics | Powered by `docs/research/04-tires/` |

## Engineering Standards

- **100% English** across code, types, research docs, commits, and releases
- **Multi-Channel Extended SemVer 2.0**: `canary` → `alpha` → `beta` → `rc` → `stable` with immutable CI build provenance (`+b<run>.<sha7>`)
- **Zero-Bureaucracy Automation**: zero-Python verification gate + autonomous headless **Bug Hunter** + DriveBench smoke suites
- **Audited Research Foundation**: peer-reviewed Pacejka **Magic Formula 6.1**, load transfer, suspension kinematics, and tire deformation documented and validated in-repo
- **Zero Scripts in Cars**: centralized runtime with `CollectionService` + `TuneId`
- **MPL-2.0 Open-Source License**
