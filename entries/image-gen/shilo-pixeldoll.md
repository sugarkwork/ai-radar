---
name: "PixelDoll"
genre: "image-gen"
url: "https://github.com/Shilo/PixelDoll"
flags: ["low-quality", "unverified"]
risk_notes: "READMEに品質上の制限として、盾の東向き歩行案2件が未採用であることと、生成画像に目視確認が必要であることが記載されています。 READMEでは、盾の東向き歩行案が未採用で、生成画像には目視確認が必要とされています。記載された動作確認は作者による報告で、独立した実測ではありません。"
repo: "Shilo/PixelDoll"
stars: 38
forks: 4
open_issues: 1
size_kb: 190644
language: "TypeScript"
created: "2026-10-21"
updated: "2026-11-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119595839278473721"]
fetched_at: "2026-11-22T15:59:26.593906+00:00"
---

# PixelDoll

> 出典の確認日時: 2026-11-22 15:58 UTC ～ 2026-11-22 15:59 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- PixelLabで作成したピクセルアートのキャラクターに、帽子・鎧・髪・武器などを別レイヤーとして追加し、色を変更できます。スプライトシートとJSONマニフェストをGodot、Unity、Phaser、GDevelopなど向けに書き出せます。RPG Maker向けには完成済み歩行シートを出力します。

## 目的・背景

- PixelLabの1画像ずつの出力から、同じグリッドとピボットに揃ったキャラクター本体・方向・動作・装備レイヤーを作るツールです。PixelDollはPixelLabの公式アプリではありません。

## 依存関係

- PixelLab REST v2 APIを利用します。生成機能を使う場合は利用者自身のAPIキーが必要です。UIにはBronze UIを依存関係として使用します。

## 実行条件

- README記載のローカル実行環境はNode.js 24.22.1と同梱のnpm 11.19.1です。`app`ディレクトリで`npm ci`、続けて`npm run dev`を実行します。デモはAPIキーなしで試せます。生成する場合は画面の「More options → Connect PixelLab」からキーを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `cd app`、`npm ci`、`npm run dev`を実行し、アプリを開きます。デモを選ぶとキーなしで操作できます。生成を試す場合は「More options → Connect PixelLab」からAPIキーを設定します。書き出しはStudioのExport画面で対象を選びます。

## 変更履歴

- 2026-12-05: 初回登録
