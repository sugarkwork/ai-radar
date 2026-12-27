---
name: "Biome"
genre: "other"
url: "https://github.com/biomejs/biome"
repo: "biomejs/biome"
license: "Apache-2.0"
stars: 26570
language: "Rust"
created: "2023-07-27"
updated: "2026-12-26"
forks: 1438
open_issues: 580
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 315348
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136895822306394406"]
fetched_at: "2026-12-27T03:31:17.179063+00:00"
---

# Biome

## 出来ること

- JavaScript、TypeScript、JSX、JSON、CSS、GraphQL、HTML、Markdown、YAML、SCSSを整形・lintできる。READMEでは750超のルール、詳細な診断、エディタ内での利用を説明している。

## 目的・背景

- Webプロジェクトの健全性を保つための開発ツールを提供するツールチェーン。formatter、linterなどの機能を共通基盤にまとめることを目指す。

## 依存関係

- READMEはNode.jsを機能要件としないと説明している。導入例はnpmで `@biomejs/biome` を開発依存として追加する方法。

## 実行条件

- README記載の導入例: `npm install --save-dev --save-exact @biomejs/biome`。Node.jsなしでの利用には手動インストール案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの日本語版が提供されている。これは製品のUI言語対応を示すものではない。（出典: https://github.com/biomejs/biome）

## 最短手順

- インストール後、`npx @biomejs/biome format --write` で整形、`npx @biomejs/biome lint --write` でlintと安全な修正、`npx @biomejs/biome check --write` で一括チェックと安全な修正、CIでは `npx @biomejs/biome ci` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
