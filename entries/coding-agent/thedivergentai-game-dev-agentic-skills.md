---
name: "Game Dev Agentic Skills (GDAS)"
genre: "coding-agent"
url: "https://github.com/thedivergentai/Game-Dev-Agentic-Skills"
repo: "thedivergentai/Game-Dev-Agentic-Skills"
license: "LGPL-3.0"
stars: 1110
language: "GDScript"
created: "2026-02-07"
updated: "2026-10-16"
forks: 69
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 48
size_kb: 31219
archived: false
flags: ["unverified"]
risk_notes: "投稿の「Godot 99套・Bevy 82套」などの内訳や効果は、確認できたREADME本文では裏付けられない。READMEはスキル数を184と表示しているが、投稿の内訳との対応は不明。README記載のエンジン最低版はGodot 4.7+、Bevy 0.20+。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Dadiefz/status/2131454058032718057"]
fetched_at: "2026-12-27T16:33:48.583811+00:00"
---

# Game Dev Agentic Skills (GDAS)

## 出来ること

- Godot 4.7+とBevy 0.20+向けのエージェント用スキルライブラリ。READMEはGodotとBevyにそれぞれ専用のハブと領域別スキルがあると説明している。v0.1.1では、ソースツリーやアセットフォルダ等から証拠台帳を作り、GodotのスタブプロジェクトまたはBevyのスタブcrateを生成するスキルも記載されている。

## 目的・背景

- ゲーム開発エージェントがエンジン別のスキルを参照し、領域ごとの作業や移行を進めるためのライブラリ。READMEでは、未知の挙動はGodot側で`pass`のまま、Bevy側の空システムは領域別スキルが補うまで空のままと説明している。

## 依存関係

- READMEは個別の依存パッケージ一覧を示していない。

## 実行条件

- READMEに記載された対象エンジンのバージョンはGodot 4.7+とBevy 0.20+。OS、追加ツール、個別スキルごとの実行条件は確認できたREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはGodot作業では`godot-master`、Bevy作業では`bevy-master`から始め、必要な領域別スキルを個別に使う構成を案内している。アセットのバイト列を複製する場合は、実際のライセンス注記と`--allow-assets`の指定が必要と説明している。

## 変更履歴

- 2026-12-27: 初回登録
