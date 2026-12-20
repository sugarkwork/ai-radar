---
name: "better-skill"
genre: "coding-agent"
url: "https://github.com/YTruman/better-skill"
repo: "YTruman/better-skill"
license: "MIT"
stars: 379
language: "unknown"
created: "2026-10-27"
updated: "2026-11-04"
forks: 30
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 3761
archived: false
flags: ["unverified"]
risk_notes: "「公式332スキルの監査」「96対85の比較」「約15分での監査」などはREADMEにある作者側の説明で、独立検証は未確認。READMEに記載のない実行条件や依存関係は不明。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2120841656752590871"]
fetched_at: "2026-12-20T23:22:06.752029+00:00"
---

# better-skill

## 出来ること

- READMEでは、Agent Skillの作成、監査、改善、比較を支援する標準として説明されている。監査では四層のP0/P1/P2スキャンとNot-To-Doチェックを行い、発見事項に証拠行番号と優先度を付けたレポートを作る。改善では監査レポートに紐づく対象を絞ったパッチと前後比較、比較では五つの指標による対照表を提示するとしている。これらの機能説明と効果の主張はREADMEに基づく。

## 目的・背景

- READMEは、Skillの記述の肥大化、トリガーの不安定さ、比較基準の不統一を課題として挙げ、選定・点検・評価・作成の基準をまとめたものと説明する。公式スキル332件の監査やskill-creatorとの採点比較もREADMEに記載されている作者側の説明で、独立に確認された結果ではない。

## 依存関係

- READMEには、SKILL.md方式でSkillを読み込むAgent環境で利用できるとある。個別の依存パッケージや追加要件はREADMEに記載されていない。

## 実行条件

- READMEはClaude Codeおよび同類のHarnessを例に挙げ、SKILL.md方式で読み込む環境を対象としている。OS、必要バージョン、具体的な実行環境の追加条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは中文Skillへの適用を明示しており、標準自体が中国語で書かれ、中国語Skillで実践したと説明している。日本語Skillへの対応はREADMEに明記されていない。（出典: https://github.com/YTruman/better-skill）

## 最短手順

- READMEの手順：1) `git clone https://github.com/YTruman/better-skill.git <あなたのスキルディレクトリ>/better-skill` でSkillディレクトリへクローンする。2) Agentに「用 better-skill 体检一下我的 xx 技能」と依頼する。3) READMEの説明では、証拠行番号付きの監査レポートを受け取る。README記載の手順であり、この環境での実行は未確認。

## 変更履歴

- 2026-12-20: 初回登録
