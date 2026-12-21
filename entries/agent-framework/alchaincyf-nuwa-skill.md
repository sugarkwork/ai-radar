---
name: "女娲.skill · Nuwa"
genre: "agent-framework"
url: "https://github.com/alchaincyf/nuwa-skill"
repo: "alchaincyf/nuwa-skill"
license: "MIT"
stars: 40898
language: "Python"
created: "2026-04-05"
updated: "2026-12-10"
forks: 5131
open_issues: 8
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 28
size_kb: 50626
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/0xGky/status/2134581824961556484"]
fetched_at: "2026-12-21T03:36:43.274049+00:00"
---

# 女娲.skill · Nuwa

## 出来ること

- READMEでは、人物やテーマについて公開情報を調査・抽出・検証し、心智モデル、判断のヒューリスティクス、表現の特徴などをまとめたAgent Skillを作成するツールと説明されています。これは作者の機能説明であり、独立した動作検証ではありません。

## 目的・背景

- 作者は、人物の公開情報から仕事の習慣だけでなく認知フレームワークや意思決定の考え方をまとめ、互換runtimeで利用できるSkillにすることを目的として説明しています。READMEには、公開表現は本人の真意と同じとは限らず、蒸留結果は調査時点のスナップショットであるという限界も記載されています。

## 依存関係

- README記載の一行インストール方法は `npx skills add alchaincyf/nuwa-skill` です。手動導入ではGitを使ったclone方法も案内されています。実行時の依存関係の詳細は、確認できたREADME本文では不明です。

## 実行条件

- READMEはAgent Skills互換runtimeでの利用を案内し、Claude Code、Codex、Cursor、OpenClaw、Hermes Agent、Gemini CLI、OpenCodeなどを例示しています。runtimeの対応範囲や個別バージョン要件の独立確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 利用中のAgent Skills対応agentに `帮我安装这个 skill：https://github.com/alchaincyf/nuwa-skill` と依頼するか、対応環境で `npx skills add alchaincyf/nuwa-skill` を実行します。
2. README記載の手動方法では、対象runtimeのskillsディレクトリへ `git clone https://github.com/alchaincyf/nuwa-skill <runtimeに対応するパス>` で配置します。
3. インストール後、agentに「蒸馏一个保罗·格雷厄姆」などと依頼してSkillを作成し、作成後は「用芒格的视角帮我分析这个投资决策」などと呼び出します。

手順は公式READMEの記載に基づきます。実用性や再現性は独立検証していません。

## 変更履歴

- 2026-12-21: 初回登録
