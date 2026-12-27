---
name: "Sno Agent Skills"
genre: "coding-agent"
url: "https://github.com/sno-ai/agent-skills"
repo: "sno-ai/agent-skills"
license: "Apache-2.0"
stars: 890
language: "Shell"
created: "2026-10-01"
updated: "2026-12-27"
forks: 665
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2921
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、作業完了を実行記録で確認する機能はplに紐づけて説明されています。また、一部スキルはSno Stationのプログラムが必要とされていますが、各スキルの必要条件の詳細は添付READMEだけでは確定できません。効果に関する記述は作者による説明で、独立した実測ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137035770028236807"]
fetched_at: "2026-12-27T17:05:28.736380+00:00"
---

# Sno Agent Skills

## 出来ること

- Claude Code、Codex、Antigravity、Grok Build、OpenCode、Hermes Agent向けのスキル集。READMEでは、別ベンダーのAIによるコードレビュー、変更の簡素化、利用上限に達する前の別エージェントへの引き継ぎなどを案内しています。作業完了を記録された実行で確認する機能は、README上ではplの説明に含まれます。

## 目的・背景

- コードレビュー、作業の引き継ぎ、作業結果の報告や確認など、コーディングエージェントを使う作業を支援するスキルをまとめています。READMEにある効果や利用例は作者の説明です。

## 依存関係

- 一部のスキルはSno Stationのプログラムが必要です。READMEはSno Stationのインストール案内を示していますが、添付READMEだけでは個々のスキルごとの依存条件をすべて特定できません。

## 実行条件

- README記載の導入方法は、プロジェクトフォルダで `npx -y skills add sno-ai/agent-skills -y` を実行する方法です。特定のスキルだけを入れる場合は `--skill <name>` を指定します。全プロジェクト向けの導入には `-g` を追加できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プロジェクトフォルダで `npx -y skills add sno-ai/agent-skills -y` を実行してスキルを導入します。2. 個別導入では `npx -y skills add sno-ai/agent-skills --skill <name> -y` を使います。3. 対話形式で選ぶ場合は `npx skills add sno-ai/agent-skills` を実行します。

## 変更履歴

- 2026-12-27: 初回登録
