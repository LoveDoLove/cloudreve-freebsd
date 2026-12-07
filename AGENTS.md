# AGENTS.md — AI Coding Agent Guidelines for cloudreve-freebsd

Welcome, AI Coding Agent. This document serves as your primary reference for understanding, maintaining, and developing within the `cloudreve-freebsd` repository.

## 1. Project Overview

`cloudreve-freebsd` is an automated build and packaging pipeline for deploying [Cloudreve](https://github.com/cloudreve/Cloudreve) (a high-performance cloud storage system) on **FreeBSD (amd64)**. 

Since upstream Cloudreve does not natively maintain pre-compiled FreeBSD release artifacts or CI pipelines for FreeBSD, this project provides:
- Automated cross-compilation workflows using GitHub Actions.
- Sysroot injection and Clang cross-compiler targeting FreeBSD 14.1/15.1.
- Automated frontend asset compilation (`cloudreve/frontend`) and embedding via `go:embed`.
- Release automation that bundles binaries and static assets into production-ready `.tar.gz` packages.

---

## 2. Repository Structure

```
cloudreve-freebsd/
├── .github/
│   └── workflows/
│       ├── build.yml             # Main CI/CD cross-compilation & release pipeline
│       ├── cleanup_all_actions.yml
│       └── cleanup_failed_actions.yml
├── docs/                         # Detailed technical documentation & whitepapers
│   ├── build-pipeline.md         # Cross-compilation & sysroot setup guide
│   ├── deployment.md             # FreeBSD deployment & rc.d service guide
│   ├── whitepaper.md             # English Project Whitepaper
│   └── whitepaper_zh.md          # Chinese Project Whitepaper (中文白皮书)
├── images/
│   └── logo.png                  # Project logo
├── build.sh                      # Local/CI build orchestration script
├── CLAUDE.md                     # Short pointer referencing AGENTS.md
├── AGENTS.md                     # This file (AI agent guide)
├── LICENSE                       # MIT License
├── README.md                     # English README (GitHub & Trendshift optimized)
└── README_zh.md                  # Simplified Chinese README
```

---

## 3. Core Architecture & Build Mechanism

### Cross-Compilation Strategy
Building Cloudreve for FreeBSD (`GOOS=freebsd`, `GOARCH=amd64`) requires CGO (`CGO_ENABLED=1`) because Cloudreve or its dependencies (such as SQLite or storage drivers) rely on C bindings.
- **Compiler**: `clang` configured with `--target=x86_64-unknown-freebsd14.1` (or matching version).
- **Sysroot**: FreeBSD base system files (`base.txz` downloaded from official FreeBSD release mirrors) extracted to `/opt/freebsd`.
- **Linker Flags (`ldflags`)**: Injected via `build.sh` to stamp build timestamps, Go version, Git author, commit hash, and release version into `github.com/cloudreve/Cloudreve/v4/pkg/conf`.

### Build Script (`build.sh`)
```bash
#!/bin/bash
# Orchestrates version stamping, asset verification, CGO environment setup, and go build.
```
To run a local build (assuming FreeBSD sysroot is prepared and `assets.zip` is present):
```bash
bash build.sh
```

---

## 4. Development & Maintenance Guidelines for Agents

1. **Adhere to Codebase Reality**: Do not fabricate features or modify upstream Go source code directly unless patching build incompatibilities. This repository manages automation, workflows, and packaging scripts.
2. **Minimalist Changes**: Follow YAGNI and minimalist principles. Keep scripts robust, portable, and clean.
3. **Documentation Sync**: When modifying workflows (`build.yml`) or build steps (`build.sh`), update `docs/build-pipeline.md` and both README files accordingly.
4. **Bilingual Awareness**: Maintain documentation updates in both English and Simplified Chinese where applicable.
