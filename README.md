<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->

<a id="readme-top"></a>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]
[![Build Status](https://github.com/LoveDoLove/cloudreve-freebsd/actions/workflows/build.yml/badge.svg)](https://github.com/LoveDoLove/cloudreve-freebsd/actions/workflows/build.yml)

<br />
<div align="center">
  <a href="https://github.com/LoveDoLove/cloudreve-freebsd">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">Cloudreve FreeBSD Build Automation</h3>

  <p align="center">
    Production-grade automated cross-compilation, asset bundling, and release CI/CD pipeline for <a href="https://github.com/cloudreve/Cloudreve">Cloudreve</a> on FreeBSD (amd64).
    <br />
    <br />
    <a href="docs/whitepaper.md"><strong>Read Whitepaper »</strong></a>
    &middot;
    <a href="README_zh.md">简体中文</a>
    &middot;
    <a href="https://github.com/LoveDoLove/cloudreve-freebsd/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/cloudreve-freebsd/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#core-features">Core Features</a></li>
    <li><a href="#architecture--build-pipeline">Architecture & Build Pipeline</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#usage--deployment">Usage & Deployment</a></li>
    <li><a href="#documentation">Documentation</a></li>
    <li><a href="#sponsorship">Sponsorship</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

## About The Project

[Cloudreve](https://github.com/cloudreve/Cloudreve) is a robust, feature-rich cloud storage and file management system that supports multiple storage providers (local, OSS, S3, OneDrive, etc.). However, official releases do not natively provide pre-compiled binaries or automated CI packaging for **FreeBSD**.

**Cloudreve FreeBSD Build Automation** bridges this gap. It provides a fully automated, reproducible cross-compilation toolchain and GitHub Actions pipeline that builds upstream Cloudreve and its React frontend for FreeBSD (`amd64`), packaging everything into a turnkey, production-ready release archive.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Core Features

- 🚀 **Automated Cross-Compilation**: Cross-compiles Go backend with CGO enabled (`CGO_ENABLED=1`) targeting FreeBSD 14.1/15.1 via Clang sysroot injection.
- 🎨 **Frontend Integration**: Automatically clones, builds (`yarn`), optimizes, and bundles the modern Cloudreve React frontend assets into `go:embed`.
- ⚙️ **CI/CD Release Pipeline**: Fully automated GitHub Actions workflow (`build.yml`) that triggers daily or on-demand, fetches the latest upstream Cloudreve tags, builds binaries, generates release tarballs, and publishes GitHub releases automatically.
- 📦 **Turnkey Artifacts**: Produces self-contained `cloudreve-freebsd-amd64.tar.gz` packages containing both the compiled binary and static assets.
- 📖 **Comprehensive Documentation**: Detailed whitepapers, build pipeline guides, and FreeBSD service deployment manuals.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Architecture & Build Pipeline

```
 ┌──────────────────────┐       ┌──────────────────────┐
 │   Cloudreve Source   │       │   Cloudreve Frontend │
 └──────────┬───────────┘       └──────────┬───────────┘
            │                              │
            ▼                              ▼
 ┌──────────────────────┐       ┌──────────────────────┐
 │ Go Compilation (CGO) │       │    Yarn Production   │
 │   GOOS=freebsd       │       │    Build (assets)    │
 └──────────┬───────────┘       └──────────┬───────────┘
            │                              │
            └───────────► ┌────────────────┴───────────┐
                          │   Packaging & Bundling     │
                          │   (assets.zip + binary)    │
                          └────────────┬───────────────┘
                                       │
                                       ▼
                          ┌────────────────────────────┐
                          │  FreeBSD Release Archive   │
                          │ cloudreve-freebsd-amd64.tgz│
                          └────────────────────────────┘
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

To build Cloudreve for FreeBSD locally:
- **Go** (latest stable)
- **Clang** cross-compiler targeting FreeBSD (`x86_64-unknown-freebsd14.1`)
- **FreeBSD base sysroot** (extracted to `/opt/freebsd`)
- **Git** & **Zip**

### Quick Build

1. Clone the repository:
   ```sh
   git clone https://github.com/LoveDoLove/cloudreve-freebsd.git
   cd cloudreve-freebsd
   ```
2. Ensure frontend assets (`assets.zip`) are placed in the project root or `application/statics/`.
3. Run the build script:
   ```sh
   bash build.sh
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage & Deployment

1. Download the latest `cloudreve-freebsd-amd64.tar.gz` from the [Releases](https://github.com/LoveDoLove/cloudreve-freebsd/releases) page.
2. Extract onto your FreeBSD target system:
   ```sh
   tar -xzf cloudreve-freebsd-amd64.tar.gz -C /usr/local/cloudreve
   ```
3. Configure and run as a service. See [FreeBSD Deployment Guide](docs/deployment.md) for detailed `rc.d` script setup and database configuration.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Documentation

Explore our structured documentation in the `docs/` directory:
- 📖 [Project Whitepaper (English)](docs/whitepaper.md) | [中文白皮书](docs/whitepaper_zh.md)
- ⚙️ [Build & Cross-Compilation Pipeline Guide](docs/build-pipeline.md)
- 🚀 [FreeBSD Service Deployment Guide](docs/deployment.md)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Sponsorship

This project is proudly supported by [ZMTO](https://www.zmto.com) as part of their open-source VPS program. We extend our sincere gratitude to ZMTO for their valuable infrastructure resources and commitment to empowering open-source innovation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are welcome! Please use the provided issue templates for bug reports and feature requests. Fork the repo, create a feature branch, and submit a pull request.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

LoveDoLove - [GitHub](https://github.com/LoveDoLove)

Project Link: [https://github.com/LoveDoLove/cloudreve-freebsd](https://github.com/LoveDoLove/cloudreve-freebsd)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->

[contributors-shield]: https://img.shields.io/github/contributors/LoveDoLove/cloudreve-freebsd.svg?style=for-the-badge
[contributors-url]: https://github.com/LoveDoLove/cloudreve-freebsd/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/LoveDoLove/cloudreve-freebsd.svg?style=for-the-badge
[forks-url]: https://github.com/LoveDoLove/cloudreve-freebsd/network/members
[stars-shield]: https://img.shields.io/github/stars/LoveDoLove/cloudreve-freebsd.svg?style=for-the-badge
[stars-url]: https://github.com/LoveDoLove/cloudreve-freebsd/stargazers
[issues-shield]: https://img.shields.io/github/issues/LoveDoLove/cloudreve-freebsd.svg?style=for-the-badge
[issues-url]: https://github.com/LoveDoLove/cloudreve-freebsd/issues
[license-shield]: https://img.shields.io/github/license/LoveDoLove/cloudreve-freebsd.svg?style=for-the-badge
[license-url]: https://github.com/LoveDoLove/cloudreve-freebsd/blob/main/LICENSE
