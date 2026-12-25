---
name: "SD Gundam Studio"
genre: "3d-motion"
url: "https://github.com/tombelieber/sd-gundam-studio"
flags: ["unverified"]
risk_notes: "単独実行できるのはFold Studyのみ。各スタジオの再構築には専用リグ、名前付き部品、生成済みマニフェストが必要。MITは独自コードとサンプルのみを対象とし、公開ビューアーのモデルデータや画像・録画は対象外。"
repo: "tombelieber/sd-gundam-studio"
stars: 9
forks: 2
open_issues: 0
size_kb: 27379
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133479818922750018"]
fetched_at: "2026-12-25T06:10:18.313903+00:00"
---

# SD Gundam Studio

## 出来ること

- READMEでは、カメラ切替とクリップ再生を備えた3Dビューアー、部品の分解・個別表示、翼の低速再生と1/60秒単位のコマ送りを紹介している。独立したFold Studyでは視点回転、時刻指定、コマ送り、Boost時のパネル傾斜を操作できる。

## 目的・背景

- 作者Tom Tangによる非公式のStrike Freedomファンプロジェクト。翼の動きと部品構造をブラウザーで観察するためのスタジオを制作したと説明している。Blenderの制作元ファイルは非公開。

## 依存関係

- 単独サンプルの手順にはNode 22.18以上、npm、WebGL2対応ブラウザーが記載されている。Three.jsを使用。スタジオ用の任意パッカーには専用GLB、JSON、ポスター等の入力が必要。

## 実行条件

- Fold Studyはリポジトリからビルドしてdist/index.htmlを開く。3つのスタジオ画面は作業途中のソースで、汎用GLBはそのままでは動かない。公開ビューアーのオフライン再訪は読み込み完了後にブラウザーのキャッシュが保持されている場合に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、git clone https://github.com/tombelieber/sd-gundam-studio.git、cd sd-gundam-studio、npm ci、npm test、npm run buildを順に実行する。dist/index.htmlをWebGL2対応ブラウザーで開き、ドラッグで回転、2.4秒に移動、前後に1/60秒ずつ操作する。Boostでパネルの傾斜を確認する。

## 変更履歴

- 2026-12-25: 初回登録
