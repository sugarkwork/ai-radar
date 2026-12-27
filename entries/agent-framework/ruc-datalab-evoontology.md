---
name: "EvoOntology"
genre: "agent-framework"
url: "https://github.com/ruc-datalab/EvoOntology"
repo: "ruc-datalab/EvoOntology"
license: "MIT"
stars: 1472
language: "Python"
created: "2026-09-15"
updated: "2026-11-29"
forks: 144
open_issues: 18
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 43
size_kb: 15190
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるDDR-Benchの20点上昇、BIRDの8.8点上昇、およびモデル別の結果は、提供されたREADME本文では確認できず、独立検証も未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2124835605259444735"]
fetched_at: "2026-12-27T11:48:39.364764+00:00"
---

# EvoOntology

## 出来ること

- READMEでは、データ上の用語・対応関係・制約などをontology layerとして扱い、MCPツール経由で必要な意味情報を取得する仕組みと説明されている。Claude Code、Codex、その他のAIエージェントとの連携、データからのontology構築、対話履歴に基づく更新を掲げている。これらはREADMEの説明であり、ここでは効果を独立検証していない。

## 目的・背景

- READMEは、テーブル名や列名などだけでは指標定義や関係性が明確でなく、エージェントが意味を推測して誤りやすい問題を挙げる。ontology layerを実データで検証し、利用時に必要な情報を取得し、更新候補を親バージョンと評価してから公開する設計としている。

## 依存関係

- READMEのQuick Startでは、Claude CodeまたはCodexのプラグインマーケットプレイスから導入する手順を示し、リポジトリのclone、仮想環境、個別のpip installは不要としている。その他の依存関係は提供されたREADME本文から確認できない。

## 実行条件

- READMEに記載された導入先はClaude CodeとCodex。利用に必要な各製品のバージョン、OS、その他の実行条件は提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `claude plugin marketplace add ruc-datalab/EvoOntology`、`claude plugin install evoontology@evoontology` を実行し、新しいセッションで `/evoontology:build-ontology` などを使う。Codexでは `codex plugin marketplace add ruc-datalab/EvoOntology`、`codex plugin add evoontology-codex@evoontology` を実行し、新しいスレッドで `$build-on` などを依頼する。提供されたREADME本文はCodexの後続例の途中で終わっているため、コマンド例全体は確認できない。

## 変更履歴

- 2026-12-27: 初回登録
