---
name: "Hollowmere"
genre: "other"
url: "https://github.com/robintrepte/hollowmere.tretu.de"
repo: "robintrepte/hollowmere.tretu.de"
stars: 6
forks: 4
open_issues: 0
size_kb: 110163
language: "GDScript"
created: "2026-10-03"
updated: "2026-11-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2130391974020776201"]
fetched_at: "2026-12-29T00:50:51.789032+00:00"
---

# Hollowmere

## 出来ること

- READMEによると、農場運営、106種のWildlingsの育成・繁殖・ターン制バトル、釣り、採掘、クエスト、オンライン協力プレイなどを備えるGodot製ゲーム。ブラウザー、Windows、macOS向けと記載されている。

## 目的・背景

- 祖母から受け継いだ農場を舞台に、Wildlingsと農場を営むゲームとして紹介されている。

## 依存関係

- ゲーム単体のローカル起動はGodot 4.7.2が必要。アカウント、クラウドセーブ、協力プレイ、MCP機能を使うバックエンドにはNakama 3.41とPostgresが必要で、MCP relayは任意。

## 実行条件

- README記載のローカル起動は `godot --path game`。Godotエディターを `.tools/Godot.app` に置くか、`godot` をPATHに通す。オンライン機能のローカル構成にはPostgresとNakamaバイナリも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Godot 4.7.2を用意し、リポジトリのルートで `godot --path game` を実行する。これはREADME記載のオフライン・ローカルセーブでの起動方法。

## 変更履歴

- 2026-12-29: 初回登録
