---
name: "jev-research-pipeline (jrp)"
genre: "agent-framework"
url: "https://github.com/shimo4228/jev-research-pipeline"
repo: "shimo4228/jev-research-pipeline"
license: "MIT"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "費用・精度・日常運用に関する数値はREADME記載の作者報告で、独立検証は確認できていない。Jevは有料で、README記載時点では公開無料枠なし。"
stars: 5
forks: 1
open_issues: 1
size_kb: 3792
created: "2026-09-23"
updated: "2026-10-26"
commits_30d: 0
commits_90d: 76
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137904187614646449"]
fetched_at: "2027-01-01T00:02:43.212873+00:00"
---

# jev-research-pipeline (jrp)

## 出来ること

- 設定した2〜4個の研究上の質問をもとに、新着論文・リポジトリを収集してJevで質問との関連性を判定し、選択したLLMで説明文を作成して、トピックごとのMarkdownノートを出力する。ノートは英語・中国語・日本語で作成できるとREADMEに記載。

## 目的・背景

- 作者は、以前のWeb検索付きLLMエージェントによる調査ループを置き換える目的で開発したと説明している。収集・判定のループはPythonコードで実行し、固定選択式の判定をJev、文章作成を選択したLLMに分担させる構成。READMEの費用比較は作者の異なる期間・設定での計測であり、品質比較ではないと明記されている。

## 依存関係

- Python 3.12、uv、TypeSafeのJev APIキー、および文章作成用のモデルまたはサービスが必要。README記載の文章作成先はChatGPT/Codex、Claude Code、Claude API、Qwen。Jevは交換不可とREADMEに記載。

## 実行条件

- 個人利用を想定したCLI。質問ごとの設定や出力先フォルダを用い、Obsidian vaultなどへMarkdownノートを出力する。Jev利用にはTypeSafeの有料APIキーが必要で、READMEは2026-10-07時点で公開無料枠なしとしている。データ送信先には設定に応じて論文・検索サービス、TypeSafe、選択した文章生成サービスが含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Try it」に従い、Python 3.12、uv、TypeSafe APIキーと文章作成先を用意し、README記載のインストール手順で導入する。`JRP_PROSE_MODEL`で文章作成先を設定し、`jrp init`で初期設定を作成する。添付README本文は`jrp init`の説明途中で終わっているため、その先の設定手順はここでは補っていない。

## 変更履歴

- 2027-01-01: 初回登録
