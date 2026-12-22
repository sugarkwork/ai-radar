---
name: "pixel-path"
genre: "coding-agent"
url: "https://github.com/jonwheatley/pixel-path"
repo: "jonwheatley/pixel-path"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEの機能説明・テスト結果は作者の記述であり、独立した実機検証は未実施。実用性と再現性は未確認。地図データの網羅性や建物の高さなどは地域により異なるとREADMEに記載がある。 GitHub APIでライセンスを確認できていません。"
stars: 356
forks: 26
open_issues: 1
size_kb: 7078
language: "JavaScript"
created: "2026-10-12"
updated: "2026-10-12"
archived: false
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122275991263309908"]
fetched_at: "2026-12-21T20:48:37.928926+00:00"
---

# pixel-path

## 出来ること

- Claude Codeスキルとして、指定した2地点間の実在道路をもとにピクセルアートのドライブ画面を生成する。READMEによると、OpenStreetMapと標高データから道路沿いの建物、地表、ランドマーク、地形を構成し、スクロールやタッチ操作で速度と進行方向を変えられる。生成物は静的ウェブサーバーで表示できる `index.html` を含むフォルダ。これらはREADMEで作者が説明している機能で、独立検証はしていない。

## 目的・背景

- 実在の道路や場所を、ゲームのレベル、旅の記録、動画素材、学習用のレンダラーや地図処理例などに使うためのツールとして説明されている。READMEには、道路沿いの建物配置や画像処理、画面の自己チェック手順も記載されている。

## 依存関係

- ルート生成にはNode.js 18以降が必要で、npmパッケージは不要とREADMEにある。実画像の生成にはRetroDiffusionのアカウント、クレジット、APIキーが必要。スクリーンショットを使う自己チェックにはNode.js 20以降、Playwright、Chromiumが必要で、これらがない場合もレイアウトと画像のチェックは実行されるとの説明。生成時はNominatim、OSRM、Overpass、AWS Terrain Tiles、Wikidataへのネットワークアクセスが必要。

## 実行条件

- READMEの導入手順は、Claude Codeで `/plugin marketplace add jonwheatley/pixel-path`、続けて `/plugin install pixel-path@pixel-path` を実行する方法、またはリポジトリのフォルダを `~/.claude/skills/pixel-path/SKILL.md` となるよう配置する方法。導入後、例として「make me a pixel path from Paris to Versailles」と依頼する。実画像を使う場合は `RETRODIFFUSION_API_KEY` を端末で設定する。キーをチャットに貼らないようREADMEは注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Codeにプラグインを追加してインストールする。2. 必要に応じてRetroDiffusionのアカウントとAPIキーを用意し、端末に `RETRODIFFUSION_API_KEY` を設定する。画像生成なしのプレースホルダーは無料とREADMEに記載。3. Claude Codeに2地点間のpixel path作成を依頼する。4. 生成されたフォルダ内の `index.html` を静的ウェブサーバー経由で開く。料金やテスト結果はREADMEに記された作者の説明であり、現在のサービス条件や独立した再現結果は確認していない。

## 変更履歴

- 2026-12-22: 初回登録
