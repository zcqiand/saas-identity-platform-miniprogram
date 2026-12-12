# SaaS マルチテナント・マルチアプリ ID プラットフォーム ミニプログラム版

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

SaaS マルチテナント・マルチアプリ ID プラットフォームのミニプログラム版（`saas-identity-platform-miniprogram`）——システム位置づけの一文（未定）。

本リポジトリは『（書籍情報未定）』のケーススタディ（未定）の実行可能な付属プロジェクトであり、書籍コードブロックの **source of truth** です。

## クイックスタート

```bash
# 前提: node + npm（依存はすべて npmmirror 経由）
npm install --registry=https://registry.npmmirror.com --legacy-peer-deps           # 依存関係のインストール（Taro 4.3 ピン留め）
npx --no prettier --check src tests config        # L1 フォーマット
npx --no eslint src tests config                  # L2 静的解析
npx --no tsc --noEmit                             # L3 型チェック
npx --no vitest run                               # L4 テスト
npx --no taro build --type weapp                  # L4.5 weapp ビルドゲート
npm run dev:weapp                                 # ローカル開発（WeChat ミニプログラムの watch ビルド）
```

## 機能特性

コア機能を機能ごとに箇条書きで記述します（`docs/functions/function-tree.md` 参照）。

## 技術スタック

| 技術 | バージョン |
| :--- | :--- |
| Taro / React | 4.3.0 ピン留め / 18.3.1（@tarojs/* は同一バージョンに統一） |
| ツールチェーン | typescript ^5.7 / vitest ^4 / eslint ^9 / prettier ^3 / webpack 5.91.0 |

> 依存バージョンは `version-lock.json` の `version_lock` と一致させ、lock 外のライブラリは導入しません。

## 関連書籍と章マッピング

| 章 | 主題 | 対応ソースファイル |
| :--- | :--- | :--- |
| （未定） | | |

## クイックリンク

- [CLAUDE.md](CLAUDE.md) — 開発規約とコーディング規範
- [システムアーキテクチャ](docs/ARCHITECTURE.md) — 構造 / 境界 / データフロー / 意思決定
- [機能仕様](docs/functions/function-tree.md) — 機能名・説明・受け入れ基準
- [今後の開発計画](PLAN.md) — TODO と反復の方向性
- [更新履歴](CHANGELOG.md) — バージョン変更履歴
