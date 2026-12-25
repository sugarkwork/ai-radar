---
name: "Evidence"
genre: "other"
url: "https://github.com/evidence-dev/evidence"
repo: "evidence-dev/evidence"
stars: 7222
forks: 476
open_issues: 63
size_kb: 322582
language: "TypeScript"
created: "2021-05-27"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 48
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135925427957088533"]
fetched_at: "2026-12-25T02:39:40.071628+00:00"
---

# Evidence

## 出来ること

- SQLとMarkdownを使ってレポートを作成できる。EvidenceのAgentやClaude Code、Cursorなどを利用した開発にも対応すると公式READMEは説明している。生成した静的サイトは自前でホストでき、Evidence Studioでの公開も案内されている。

## 目的・背景

- コードベースのBIレポート作成ツール。READMEでは、ドラッグ＆ドロップ型のBIツールに代わるオープンソースの選択肢として紹介されている。

## 依存関係

- READMEには具体的な依存パッケージやバージョン要件の記載がない。Claude CodeやCursorは開発方法の例として挙げられている。

## 実行条件

- macOS・Linux・Windows向けのインストール手順が掲載されている。必要なランタイムのバージョンはREADMEでは不明。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. OSに対応する公式インストール手順を確認する。macOS・Linuxでは `https://evidence.studio/install.sh`、Windowsでは `https://evidence.studio/install.ps1` が案内されている。
2. `evidence help` でCLIのヘルプを確認する。
3. `evidence init my-project` でプロジェクトを作成する。
4. `cd my-project` の後、`evidence dev` で開発を開始する。
5. 公開時はEvidence Studioまたは生成された静的サイトのセルフホスティングを選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
