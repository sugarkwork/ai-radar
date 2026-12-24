---
name: "blip"
genre: "other"
url: "https://github.com/picogeeks/blip"
repo: "picogeeks/blip"
license: "MIT"
stars: 453
language: "Rust"
created: "2026-12-02"
updated: "2026-12-24"
forks: 19
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14845
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2136099600293392738"]
fetched_at: "2026-12-24T16:45:45.329327+00:00"
---

# blip

## 出来ること

- 端末上で速度測定を行い、TUIまたはCLIで利用できます。READMEではレイテンシ・ダウンロード・アップロードの表示、JSON/CSV/Markdown等の出力、ローカル履歴の保存と閲覧、テーマ設定、診断機能を説明しています。測定結果や品質評価の有効性は独立に確認していません。

## 目的・背景

- READMEでは、軽量なRust製インターネット速度測定ユーティリティとして説明されています。

## 依存関係

- READMEによると、ratatui、crossterm、clap、ureq/rustls、rusqliteを使用し、ランタイムのシステムライブラリ依存がない単体バイナリとされています。

## 実行条件

- README記載の配布バイナリはmacOS arm64/x86_64、Linux aarch64/x86_64、Windows x86_64に対応。Windowsは10/11が記載されています。ソースからビルドする場合はRust 1.75以降とcargoが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、macOS/Linuxは公式インストーラーを実行し、WindowsはPowerShellインストーラーを実行します。起動後は `blip` でTUI、`blip --cli` で単発CLI測定を実行できます。

## 変更履歴

- 2026-12-24: 初回登録
