# Build & Cross-Compilation Pipeline Guide

This technical guide explains how cross-compilation, sysroot preparation, frontend bundling, and GitHub Actions CI are implemented in `cloudreve-freebsd`.

---

## 1. Overview of the Build Process

The build pipeline consists of four main stages:
1. **Frontend Asset Compilation**: React SPA is built using Node.js and Yarn, optimized for production, stripped of sourcemaps, and packaged into `assets.zip`.
2. **FreeBSD Sysroot Provisioning**: FreeBSD base system (`base.txz`) is downloaded and deployed to `/opt/freebsd` to provide C header files and libraries required for CGO compilation.
3. **Upstream Source Synchronization**: Clones the latest tagged release of upstream [Cloudreve](https://github.com/cloudreve/Cloudreve).
4. **CGO Cross-Compilation**: Compiles the binary targeting `freebsd/amd64` using Clang with custom sysroot and injected `ldflags`.

---

## 2. Detailed Script Breakdown (`build.sh`)

```bash
#!/bin/bash

appName="cloudreve"
builtAt="$(date +'%F %T %z')"
goVersion=$(go version | sed 's/go version //')
gitAuthor="$(git log --pretty=format:'%an <%ae>' -1)"
gitCommit=$(git log --pretty=format:"%h" -1)
version=$(git describe --long --tags --dirty --always)

# Inject metadata into Cloudreve configuration package
ldflags="\
-w -s \
-X 'github.com/cloudreve/Cloudreve/v4/pkg/conf.BuiltAt=$builtAt' \
-X 'github.com/cloudreve/Cloudreve/v4/pkg/conf.GoVersion=$goVersion' \
-X 'github.com/cloudreve/Cloudreve/v4/pkg/conf.GitAuthor=$gitAuthor' \
-X 'github.com/cloudreve/Cloudreve/v4/pkg/conf.LastCommit=$gitCommit' \
-X 'github.com/cloudreve/Cloudreve/v4/pkg/conf.BackendVersion=$version' \
"
```

### Environment Variables for CGO Cross-Compilation
```bash
export CGO_ENABLED=1
export CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"
export GOOS=freebsd
export GOARCH=amd64
```

---

## 3. GitHub Actions Workflow (`.github/workflows/build.yml`)

The CI workflow automates the entire end-to-end release process:
- **Triggers**: Manual dispatch (`workflow_dispatch`) or daily schedule (`0 0 * * *`).
- **Steps**:
  1. Set up Node.js (v22).
  2. Clone `cloudreve/frontend`, install dependencies, and build static assets (`assets.zip`).
  3. Download FreeBSD release base (`base.txz`) and unpack to `/opt/freebsd`.
  4. Clone upstream Cloudreve tag, inject frontend assets and `assets.zip`.
  5. Execute `build.sh` to produce the FreeBSD binary.
  6. Package binary and static web assets into `cloudreve-freebsd-amd64.tar.gz`.
  7. Publish release and artifacts via `softprops/action-gh-release`.
