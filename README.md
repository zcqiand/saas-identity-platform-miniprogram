# SaaS Multi-Tenant Multi-App Identity Platform — Mini-Program Client

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

The mini-program client of the SaaS Multi-Tenant Multi-App Identity Platform (`saas-identity-platform-miniprogram`) — one-line system positioning (TBD).

This repository is the runnable companion project for the case study (TBD) of "(book info TBD)" and serves as the **source of truth** for the book's code blocks.

## Quick Start

```bash
# Prerequisites: node + npm (all dependencies via npmmirror)
npm install --registry=https://registry.npmmirror.com --legacy-peer-deps           # Install dependencies (Taro 4.3 pinned)
npx --no prettier --check src tests config        # L1 formatting
npx --no eslint src tests config                  # L2 static analysis
npx --no tsc --noEmit                             # L3 types
npx --no vitest run                               # L4 tests
npx --no taro build --type weapp                  # L4.5 weapp build gate
npm run dev:weapp                                 # Local development (watch build for the WeChat mini-program)
```

## Features

Core features are described point by point by feature (see `docs/functions/function-tree.md`).

## Tech Stack

| Technology | Version |
| :--- | :--- |
| Taro / React | 4.3.0 pinned / 18.3.1 (@tarojs/* aligned to the same version) |
| Toolchain | typescript ^5.7 / vitest ^4 / eslint ^9 / prettier ^3 / webpack 5.91.0 |

> Dependency versions match the `version_lock` in `version-lock.json`; no libraries outside the lock are introduced.

## Companion Books and Chapter Mapping

| Chapter | Topic | Source Files |
| :--- | :--- | :--- |
| (TBD) | | |

## Quick Links

- [CLAUDE.md](CLAUDE.md) — Development conventions and coding standards
- [Architecture](docs/ARCHITECTURE.md) — Structure / Boundaries / Data Flow / Decisions
- [Function Spec](docs/functions/function-tree.md) — Feature names, descriptions, and acceptance criteria
- [Future Development Plan](PLAN.md) — TODOs and iteration roadmap
- [Changelog](CHANGELOG.md) — Version change history
