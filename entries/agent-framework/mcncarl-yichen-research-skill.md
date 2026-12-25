---
name: "Yichen Research"
genre: "agent-framework"
url: "https://github.com/mcncarl/yichen-research-skill"
repo: "mcncarl/yichen-research-skill"
license: "MIT"
stars: 247
language: "Python"
created: "2026-12-11"
updated: "2026-12-24"
forks: 37
open_issues: 0
commits_30d: 85
commit_cadence: "daily"
commits_90d: 85
size_kb: 2303
archived: false
flags: ["unverified"]
risk_notes: "READMEはXを対応プラットフォームに挙げているが、Xで利用できる具体的な操作や取得条件は、提示されたREADMEだけでは確認できない。元投稿の各ツールの性能値・制限は独立に確認していない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yttySs/status/2136439112400011510"]
fetched_at: "2026-12-25T23:18:02.707824+00:00"
---

# Yichen Research

## 出来ること

- Claude Code、CodexなどのAIエージェント向け調査Skill。READMEによると、対応するソーシャルプラットフォームの投稿・コメントを調べ、競合価格や財務・業界レポートなどの市場情報も調査してレポートを作成する。主な調査結果には元投稿へのリンクを付ける。対応プラットフォーム一覧にはXが含まれる。

## 目的・背景

- READMEでは、投稿やコメントにある利用者の声をエージェントが調べにくい課題に対し、公開情報と市場情報をまとめて調査するSkillとして紹介されている。

## 依存関係

- インストール例はNode.jsのnpxを使用。Skillの実行にはPython 3.9以上が必要とREADMEに記載されている。無料ソースで不足するデータや大量取得ではSocialBatchAPIを利用できるが、ライブ検索の利用条件はプラットフォームごとに異なる。

## 実行条件

- READMEにはClaude Code、Codex、その他のAIエージェントに対応するとある。利用できる操作はプラットフォームごとに異なるため、READMEはmatrixで確認するよう案内している。ライブ取得ではデータ提供者への公開クエリやリンク送信が発生する場合があり、有料収集には別途承認とクレジット上限が必要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール方法は `npx skills add mcncarl/yichen-research-skill`。インストール後、エージェントでSkillを選択して新しいチャットを開く。READMEには、ローカルのサンプルCSVをオフライン分析する例と、公開TikTokコメントを最大3件読む例も掲載されている。

## 変更履歴

- 2026-12-25: 初回登録
