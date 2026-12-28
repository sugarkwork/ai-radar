---
name: "Restaurant AI Skills"
genre: "agent-framework"
url: "https://github.com/heep-ai/restaurant-ai-skills"
repo: "heep-ai/restaurant-ai-skills"
license: "MIT"
stars: 283
language: "Python"
created: "2026-11-19"
updated: "2026-11-19"
forks: 11
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 115
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125190362742374569"]
fetched_at: "2026-12-28T02:59:44.511099+00:00"
---

# Restaurant AI Skills

## 出来ること

- レストランのメニュー、予約、レビュー、売上データなどを使い、料理の貢献分析、予約枠の検討、グループ予約の提案、販促、SEO監査、食品廃棄の分析、レビュー返信、スタッフ研修などを行うための13個のスキルを提供する。各スキルは必要なものだけ導入できる。

## 目的・背景

- レストラン運営者や代理店、AIアシスタント利用者が、店舗の事実や提供ファイルに基づいた分析、草案、行動計画を作るためのスキル集。READMEには、同梱の架空データを用いた作業例も掲載されている。

## 依存関係

- 導入例ではNode.jsとnpxを使用する。Agent Skills形式で、skills CLIはClaude Code、Codex、Cursor、OpenClawなどに対応するとREADMEに記載。実行時の機能はクライアントと利用可能なツールに依存する。

## 実行条件

- 選んだスキルのSKILL.mdと関連する参照資料をAIアシスタントに読み込ませ、依頼内容を与えて利用する。接続ツールがなくても、事実やファイルを貼り付けて使えるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsとnpxを用意し、`npx skills add heep-ai/restaurant-ai-skills --list`で導入可能なスキルを確認する。通常の導入は`npx skills add heep-ai/restaurant-ai-skills`。例としてClaude Codeに特定スキルだけ導入する場合は`npx skills add heep-ai/restaurant-ai-skills --skill restaurant-menu-profitability -a claude-code`。

## 変更履歴

- 2026-12-28: 初回登録
