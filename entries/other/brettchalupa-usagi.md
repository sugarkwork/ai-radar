---
name: "Usagi"
genre: "other"
url: "https://github.com/brettchalupa/usagi"
repo: "brettchalupa/usagi"
license: "Unlicense"
stars: 887
language: "Rust"
created: "2026-04-24"
updated: "2026-11-24"
forks: 42
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 5147
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125884770945061037"]
fetched_at: "2026-12-30T18:35:49.033323+00:00"
---

# Usagi

## 出来ること

- Lua 5.5で2Dピクセルアートゲームを作成できる。`usagi dev`はコードやアセットの保存を監視し、ゲーム状態を保ったまま変更を反映する。`usagi export`はLinux、macOS、Windows、Web向けの配布物と、ポータブルな`.usagi`バンドルを書き出す。組み込み一時停止メニューには効果音・音楽の音量、フルスクリーン切り替え、ゲームごとのキーボード・ゲームパッド再割り当てがある。これらは公式READMEに記載された機能説明。

## 目的・背景

- 素早い2Dピクセルアート試作向け。READMEでは、中規模から大規模の完成度を求めるゲームには向かないとしている。

## 依存関係

- READMEには、実行時の追加依存関係の一覧は記載されていない。

## 実行条件

- README記載の言語はLua 5.5。公式配布先から利用環境向けのUsagi実行ファイルを取得する手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Usagi実行ファイルを用意し、`usagi init my_game`、`cd my_game`、`usagi dev`の順に実行してプロジェクトを作成・起動する。`main.lua`を編集して保存すると、READMEの説明では再起動せずに変更が反映される。

## 変更履歴

- 2026-12-30: 初回登録
