# SaaS 多租戶多應用身份平臺小程式端

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

SaaS 多租戶多應用身份平臺小程式端（`saas-identity-platform-miniprogram`）——一句話系統定位（待補）。

本倉為《（書稿資訊待補）》案例（待補）的可執行配套工程，是書稿程式碼塊的 **source of truth**。

## 快速開始

```bash
# 前置：node + npm（依赖一律走 npmmirror）
npm install --registry=https://registry.npmmirror.com --legacy-peer-deps           # 安装依赖（Taro 4.3 钉版）
npx --no prettier --check src tests config        # L1 格式
npx --no eslint src tests config                  # L2 静态
npx --no tsc --noEmit                             # L3 类型
npx --no vitest run                               # L4 测试
npx --no taro build --type weapp                  # L4.5 weapp 构建门
npm run dev:weapp                                 # 本地开发（watch 构建微信小程序）
```

## 功能特性

按特性分點描述核心功能（見 `docs/functions/function-tree.md`）。

## 技術棧

| 技術 | 版本 |
| :--- | :--- |
| Taro / React | 4.3.0 釘版 / 18.3.1（@tarojs/* 同版本收口） |
| 工具鏈 | typescript ^5.7 / vitest ^4 / eslint ^9 / prettier ^3 / webpack 5.91.0 |

> 依賴版本與 `version-lock.json` 的 `version_lock` 一致，不引入 lock 外的庫。

## 配套書籍及章節對映

| 章 | 主題 | 對應原始檔 |
| :--- | :--- | :--- |
| （待補） | | |

## 快速連結

- [CLAUDE.md](CLAUDE.md) — 開發約定與編碼規範
- [系統架構.md](docs/ARCHITECTURE.md) — 結構 / 邊界 / 資料流 / 決策
- [功能規格.md](docs/functions/function-tree.md) — 功能名稱、描述與驗收標準
- [未來開發計劃](PLAN.md) — 待辦與迭代方向
- [更新日誌](CHANGELOG.md) — 版本變更記錄
