---
name: "Sprite stack animation"
genre: "other"
url: "https://github.com/loktar00/sprite-stack-animation"
repo: "loktar00/sprite-stack-animation"
license: "MIT"
stars: 98
language: "JavaScript"
created: "2026-11-21"
updated: "2026-11-21"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 18798
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2125937620597493782"]
fetched_at: "2026-12-31T04:45:57.411629+00:00"
---

# Sprite stack animation

## 出来ること

- PNGの各スライスをHTML Canvasに描画し、スプライトスタックのキャラクターを歩かせる。距離を基準に歩行を進め、接地中の足をワールド上の固定点に保ち、二本ボーンIKで膝と肘を解く。キャラクター設定の変更、PNGストリップの手描き、表示・歩行パラメータの調整、GIF/MP4出力の手順がREADMEにある。

## 目的・背景

- スプライトスタックのキャラクターを、通常の2D Canvasで歩行表示するスターターキット。READMEは入力が平面画像で、メッシュ・深度バッファ・シェーダーを使わないと説明している。

## 依存関係

- 基本表示はブラウザで動作し、インストール不要。素材生成手順ではNode.jsを使用し、追加パッケージは不要と記載。GIF/MP4作成にはPython、Playwright、Chromium、ffmpegが必要と記載。

## 実行条件

- index.htmlをブラウザで開く。READMEによるとローカルファイルまたは静的サーバーで実行可能。GIF/MP4作成はPlaywrightとChromium、ffmpegを導入してtools/encode.shを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得する。
2. character.jsのmaterials、parts、rig、view、walk、drawを編集する。
3. 必要な場合は`node tools/build-art.js`でPNGストリップ等を生成する。
4. index.htmlを開いて表示を確認し、設定を変えて再読み込みする。
5. GIF/MP4はREADME記載のtools/encode.shを使う。

## 変更履歴

- 2026-12-31: 初回登録
