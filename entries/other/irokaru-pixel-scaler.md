---
name: "pixel-scaler"
genre: "other"
url: "https://github.com/irokaru/pixel-scaler"
repo: "irokaru/pixel-scaler"
stars: 264
forks: 27
open_issues: 11
size_kb: 17029
language: "TypeScript"
created: "2020-11-04"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 9
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123265007358296357"]
fetched_at: "2026-12-24T17:05:19.823049+00:00"
---

# pixel-scaler

## 出来ること

- READMEでは、ピクセルアートの拡大ツールと説明されています。スケーリングライブラリとしてxBRjsを挙げ、Sharp modeにはcleanEdgeを挙げています。

## 目的・背景

- READMEは用途をピクセルアートの拡大としています。

## 依存関係

- 開発環境としてbun（1.4.4以上）とRust（1.90.0以上）を記載。RustはTauri開発に必要とされています。依存関係のインストール手順は`bun install`です。

## 実行条件

- 開発サーバーは`bun run dev`、Tauri開発サーバーは`bun run dev:tauri`。本番ビルドは`bun run build`、Tauriビルドは`bun run build:tauri`と記載されています。READMEの開発環境欄にはbunとRustのバージョン条件があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発環境を用意し、`bun install`で依存関係をインストールしてから、`bun run dev`を実行します。

## 変更履歴

- 2026-12-24: 初回登録
