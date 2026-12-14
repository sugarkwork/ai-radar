---
name: "dsh-workflows"
genre: "prompt-design"
url: "https://github.com/Minglink/dsh-workflows"
repo: "Minglink/dsh-workflows"
license: "MIT"
stars: 369
language: "Python"
created: "2026-11-01"
updated: "2026-12-08"
forks: 163
open_issues: 2
commits_30d: 30
commit_cadence: "daily"
commits_90d: 36
size_kb: 8365
archived: false
flags: ["unverified"]
risk_notes: "投稿文のCodex-X、Provider切替、Codex向けプロンプト注入・Skills/MCP管理機能は、対象リポジトリのREADMEでは確認できない。対象リポジトリのREADMEはDeepSeek Harnessとdsh-jailbreak-workflowプラグイン向けワークフロー集として説明している。README記載の性能・研究指標は独立検証していない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/NFT_Chen/status/2121559611308146855"]
fetched_at: "2026-12-14T19:42:07.517785+00:00"
---

# dsh-workflows

## 出来ること

- 公式READMEによると、DeepSeek Harnessとdsh-jailbreak-workflowプラグイン（v1.0.0以降）、汎用MCPランタイム向けのLLM安全性・レッドチーム研究ワークフローを7パック収録。各`.jbwf.zip`をダウンロードしてインポートする構成で、プローブ、境界評価、複数ターン評価、検証、レポート生成などのワークフローが掲載されている。これはREADMEの記載であり、効果や評価値を独立確認したものではない。

## 目的・背景

- READMEは、公開論文等をもとにLLMの境界評価やレッドチーム研究を行うためのワークフロー合集と説明している。掲載の研究指標や性能値はREADMEの主張として扱う。

## 依存関係

- README記載のホストはDeepSeek Harnessとdsh-jailbreak-workflowプラグイン（v1.0.0以降）、および汎用MCPランタイム。

## 実行条件

- READMEは各`.jbwf.zip`のインポート実行を案内している。対象OS、具体的なランタイム要件や必要なAPI資格情報は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、まずdsh-jailbreak-workflowプラグインの導入方法をその公式リポジトリで確認し、次にこのリポジトリから利用する`.jbwf.zip`をダウンロードしてインポートする。READMEには、収録ワークフローが`dsh-jailbreak-workflow 1.0.0`で構造検証されたとの記載があるが、動作を独立確認したものではない。

## 変更履歴

- 2026-12-14: 初回登録
