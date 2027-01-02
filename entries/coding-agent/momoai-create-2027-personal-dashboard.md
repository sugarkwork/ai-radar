---
name: "2027 Personal Dashboard"
genre: "coding-agent"
url: "https://github.com/Momoai-create/2027-personal-dashboard"
repo: "Momoai-create/2027-personal-dashboard"
license: "unknown"
stars: 14
language: "HTML"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 32376
archived: false
flags: ["unverified"]
risk_notes: "READMEは記録を現在のブラウザーに保存し、端末間・Web版とオフライン版の自動同期はないと説明している。リポジトリのライセンスはGitHub API上で不明。READMEの機能説明は作者の記述であり、独立した実機検証は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/momoai_daily/status/2138967342189101235"]
fetched_at: "2027-01-01T23:02:30.747089+00:00"
---

# 2027 Personal Dashboard

## 出来ること

- 四季と朝夕の変化を取り入れた2027年の個人プランナーを提供する。タスク等の進捗を登山者の移動として表示し、キャラクターや衣装を変更できる。デスクトップとスマートフォン向けの画面があり、READMEは十個のページを案内している。中国語・英語を切り替えられるとREADMEに記載。

## 目的・背景

- 作者はX上で共有された2027年の手帳を参考に、四季・朝夕の景観、キャラクター変更、スマートフォン向け縦画面を加えたと説明している。

## 依存関係

- ソースからのビルドにはNode.js 22.13以上が必要。README記載の生成スクリプトはPython 3.9以上を必要とする。

## 実行条件

- 生成した単一HTMLはブラウザーで開いて利用できるとREADMEに記載。記録と写真は現在のブラウザーに保存され、端末間やWeb版・オフライン版の自動同期はない。

対応言語: READMEは看板の表示言語として中国語（簡体字）と英語の切替を案内している。（出典: https://github.com/Momoai-create/2027-personal-dashboard）
日本語対応: READMEが案内する看板の表示言語は中国語（簡体字）と英語。日本語表示への対応はREADMEに記載がない。（出典: https://github.com/Momoai-create/2027-personal-dashboard）

## 最短手順

- READMEの案内に従い、PROMPT.mdまたは配布SkillをCodex/Claudeで利用する。Skillを使う場合はZIPを展開し、SKILL.mdを含むfour-seasons-plannerフォルダーを ~/.codex/skills/ に配置してCodexを再起動する。スクリプトで生成する場合はPython 3.9以上で `python3 scripts/create_planner.py --lang zh --output "local/planner.html" --name "Name" --avatar female --season autumn --period evening --word "Keyword"` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
