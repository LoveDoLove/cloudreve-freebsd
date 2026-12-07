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

  <h3 align="center">Cloudreve FreeBSD 构建与自动化</h3>

  <p align="center">
    专为 FreeBSD (amd64) 平台打造的 <a href="https://github.com/cloudreve/Cloudreve">Cloudreve</a> 生产级自动化交叉编译、静态前端打包与发布流水线。
    <br />
    <br />
    <a href="docs/whitepaper_zh.md"><strong>阅读白皮书 »</strong></a>
    &middot;
    <a href="README.md">English</a>
    &middot;
    <a href="https://github.com/LoveDoLove/cloudreve-freebsd/issues/new?labels=bug&template=bug-report---.md">报告 Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/cloudreve-freebsd/issues/new?labels=enhancement&template=feature-request---.md">提出新特性</a>
  </p>
</div>

<details>
  <summary>目录</summary>
  <ol>
    <li><a href="#关于项目">关于项目</a></li>
    <li><a href="#核心特性">核心特性</a></li>
    <li><a href="#架构与构建流水线">架构与构建流水线</a></li>
    <li><a href="#快速上手">快速上手</a></li>
    <li><a href="#使用与部署">使用与部署</a></li>
    <li><a href="#文档体系">文档体系</a></li>
    <li><a href="#赞助支持">赞助支持</a></li>
    <li><a href="#参与贡献">参与贡献</a></li>
    <li><a href="#开源协议">开源协议</a></li>
    <li><a href="#联系方式">联系方式</a></li>
  </ol>
</details>

## 关于项目

[Cloudreve](https://github.com/cloudreve/Cloudreve) 是一款功能强大的公私合云网盘系统，支持多种云存储提供商（本地存储、OSS、S3、OneDrive 等）。然而，官方目前并未原生提供针对 **FreeBSD** 系统的预编译二进制文件或自动化 CI 打包方案。

**Cloudreve FreeBSD Build Automation** 正是为了填补这一空白而生。它提供了一套完全自动化、可复现的交叉编译工具链与 GitHub Actions 工作流，能够将上游 Cloudreve 源码及其 React 前端打包为开箱即用的 FreeBSD (`amd64`) 生产环境发行包。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 核心特性

- 🚀 **自动化交叉编译**：在 Linux 环境下启用 CGO (`CGO_ENABLED=1`)，借助 FreeBSD Clang sysroot 交叉编译高性能 Go 后端。
- 🎨 **前端深度集成**：自动拉取、构建 (`yarn`)、优化并嵌入 Cloudreve React 前端静态资产至 `go:embed`。
- ⚙️ **全自动 CI/CD**：通过 GitHub Actions 工作流 (`build.yml`) 实现定时或手动触发，自动同步上游 Cloudreve 最新标签并发布 Release。
- 📦 **开箱即用打包**：输出包含二进制文件与静态资源的 `cloudreve-freebsd-amd64.tar.gz` 压缩包。
- 📖 **专业文档体系**：配套完整的中英文双语白皮书、交叉编译指南与 FreeBSD 服务部署手册。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 架构与构建流水线

```
 ┌──────────────────────┐       ┌──────────────────────┐
 │   Cloudreve 核心源码   │       │   Cloudreve 前端源码  │
 └──────────┬───────────┘       └──────────┬───────────┘
            │                              │
            ▼                              ▼
 ┌──────────────────────┐       ┌──────────────────────┐
 │ Go 交叉编译 (CGO启用)  │       │  Yarn 生产环境编译    │
 │   GOOS=freebsd       │       │    (静态资源构建)     │
 └──────────┬───────────┘       └──────────┬───────────┘
            │                              │
            └───────────► ┌────────────────┴───────────┐
                          │     打包与资产内嵌归档      │
                          │   (assets.zip + 二进制)    │
                          └────────────┬───────────────┘
                                       │
                                       ▼
                          ┌────────────────────────────┐
                          │   FreeBSD 生产环境发行包    │
                          │ cloudreve-freebsd-amd64.tgz│
                          └────────────────────────────┘
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 快速上手

### 环境准备

在本地构建 FreeBSD 版 Cloudreve 需要：
- **Go** (最新稳定版)
- **Clang** 交叉编译器 (支持目标架构 `x86_64-unknown-freebsd14.1`)
- **FreeBSD 基础系统 sysroot** (解压至 `/opt/freebsd`)
- **Git** & **Zip**

### 本地构建命令

1. 克隆仓库：
   ```sh
   git clone https://github.com/LoveDoLove/cloudreve-freebsd.git
   cd cloudreve-freebsd
   ```
2. 确保前端资源压缩包 `assets.zip` 已放置于项目根目录或 `application/statics/` 下。
3. 运行构建脚本：
   ```sh
   bash build.sh
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 使用与部署

1. 从 [Releases](https://github.com/LoveDoLove/cloudreve-freebsd/releases) 页面下载最新的 `cloudreve-freebsd-amd64.tar.gz`。
2. 在 FreeBSD 目标服务器上解压：
   ```sh
   tar -xzf cloudreve-freebsd-amd64.tar.gz -C /usr/local/cloudreve
   ```
3. 配置并作为系统服务运行。详见 [FreeBSD 部署指南](docs/deployment.md) 中的 `rc.d` 脚本配置与数据库初始化说明。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 文档体系

欢迎查阅 `docs/` 目录下的深度技术文档：
- 📖 [项目白皮书 (中文)](docs/whitepaper_zh.md) | [Whitepaper (English)](docs/whitepaper.md)
- ⚙️ [交叉编译与构建流水线指南](docs/build-pipeline.md)
- 🚀 [FreeBSD 服务部署与运维指南](docs/deployment.md)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 赞助支持

本项目荣幸地获得 [ZMTO](https://www.zmto.com) 开源 VPS 计划的大力支持。在此向 ZMTO 致以最诚挚的谢意，感谢其为开源创新提供的优质基础设施与资源保障。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 参与贡献

欢迎参与贡献！请使用提供的 Issue 模板提交 Bug 报告或功能建议。Fork 本仓库，创建您的特性分支，并提交 Pull Request。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 开源协议

本项目基于 MIT 协议开源。详见 `LICENSE` 文件。

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## 联系方式

LoveDoLove - [GitHub](https://github.com/LoveDoLove)

项目链接：[https://github.com/LoveDoLove/cloudreve-freebsd](https://github.com/LoveDoLove/cloudreve-freebsd)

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
