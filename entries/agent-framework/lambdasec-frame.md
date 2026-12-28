---
name: "Frame"
genre: "agent-framework"
url: "https://github.com/lambdasec/frame"
repo: "lambdasec/frame"
license: "Apache-2.0"
stars: 150
language: "Python"
created: "2025-11-16"
updated: "2026-12-25"
forks: 33
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 24787
archived: false
flags: ["unverified"]
risk_notes: "投稿およびREADMEにある検出数・比較性能・誤検知抑制・修正検証等の効果は、ここでは独立に実測していない。README末尾以降の記載は入力に含まれず、依存関係や実行条件の詳細は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/latent_node/status/2125493155395182793"]
fetched_at: "2026-12-28T15:40:06.392976+00:00"
---

# Frame

## 出来ること

- READMEによると、Frameはコード、依存関係、シークレット、IaC、コンテナ、AIアプリ、稼働中アプリを検査するセキュリティエージェント。コードではPython、JavaScript/TypeScript、Java、C#、C/C++を対象とし、taint/dataflowやsolverによる到達性検証を掲げている。READMEは、脆弱性の証明、実行可能な再現、修正後の再検査、ランタイムのペネトレーションテスト等を説明している。これらの性能・効果は作者の説明であり、独立実測ではない。

## 目的・背景

- READMEは、コードから稼働中アプリまでの検査を一つのツールにまとめ、各検出結果を証拠の段階（matched、data-flow、solver-verified、exploit-confirmed、runtime-confirmed）で示す設計を説明している。作者はBAC-Benchで30件中22件を検出し、CodeQLとSemgrepは0件と記載している。比較条件や結果はREADME上の作者の主張として扱う。

## 依存関係

- 入力されたREADME抜粋では、Z3および分離論理エンジンへの言及がある。インストール依存パッケージや完全な依存一覧は確認できない。

## 実行条件

- READMEはオフライン実行可能と説明している。具体的なOS、Pythonバージョン、必要な外部サービス、認証条件などは入力されたREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 入力されたREADME抜粋には、具体的なインストール・起動コマンドが含まれていないため、ここでは記載しない。

## 変更履歴

- 2026-12-28: 初回登録
