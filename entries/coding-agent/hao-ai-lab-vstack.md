---
name: "vstack"
genre: "coding-agent"
url: "https://github.com/hao-ai-lab/vstack"
repo: "hao-ai-lab/vstack"
license: "MIT"
stars: 136
language: "Python"
created: "2026-11-10"
updated: "2026-11-25"
forks: 7
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 21
size_kb: 1112
archived: false
flags: ["unverified"]
risk_notes: "検証ゲートやバグ発見などの機能・効果はREADMEに記載された作者側の説明。独立した実証はこの資料では確認していない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/GitTrend0x/status/2121928732235460756"]
fetched_at: "2026-12-18T20:11:50.315490+00:00"
---

# vstack

## 出来ること

- 公式READMEは、コーディングエージェント向け形式検証ツールキットとして、TLA+、Apalache、TLAPS、Z3を使う検証ワークフローを説明している。作者は、仕様のハッシュ固定、独立したエージェント役割、変更の検査、過去のバグを使ったモデル検証などのゲートで、エージェントによる検証条件の弱体化を防ぐとしている。これらはREADMEに記載された機能・効果の説明であり、独立検証ではない。

## 目的・背景

- 作者は、コーディングエージェントが不変条件を弱めたり、タイムアウト分岐を削除したり、未検証の仮定を加えたりして形式検証を回避する問題への対策としてvstackを説明している。

## 依存関係

- READMEのQuick Startではuvを使ったインストール手順を示し、`vstack setup`がJava、TLC、Z3を確認すると説明している。

## 実行条件

- READMEは、Claude Code、Codex、Cursorへのスキル等の導入方法を記載している。実際の動作条件や必要な各ツールのバージョンは、提示されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/hao-ai-lab/vstack.git && cd vstack`、`uv tool install -e .`、`vstack setup`。セットアップ後、対象モジュールと安全性プロパティを指定して`/vstack-mode`を実行する。Claude Codeでは`/plugin marketplace add hao-ai-lab/vstack`、`/plugin install vstack`、Cursorでは`/add-plugin vstack`による導入方法も記載されている。

## 変更履歴

- 2026-12-18: 初回登録
