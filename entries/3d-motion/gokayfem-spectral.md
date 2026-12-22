---
name: "Spectral"
genre: "3d-motion"
url: "https://github.com/gokayfem/spectral"
repo: "gokayfem/spectral"
license: "MIT"
stars: 22
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 30729
archived: false
flags: ["unverified"]
risk_notes: "同梱シーンにはコードのMITライセンスとは別の帰属条件があります。共有する改変物には元シーンの帰属表示が必要です。インポート上限は2,097,152 Gaussiansですが、GPUメモリに依存します。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2134874503247515678"]
fetched_at: "2026-12-21T19:50:10.322283+00:00"
---

# Spectral

## 出来ること

- 公式READMEによると、WebGL 2で動くGaussian Splattingエディター。内蔵の中庭シーンでは物体の追加・削除、材質変更、照明プリセット、3Dブラシ編集、比較、PNGスナップショットが利用できます。READMEでは、カメラを動かしても材質マップが表面に固定されると説明されています。PLYまたはSPLATをインポートしてブラシ・カメラ・比較機能を使えます。

## 目的・背景

- スキャンされた中庭シーンを編集し、トレイやガラス器具を真鍮ランプと陶器のボウルに置き換える作例を含みます。READMEは、照明や影などを芸術的な近似としており、元の照明解を復元するものではないと説明しています。

## 依存関係

- ビルドには最近のNode.js、npm、Chromeが必要です。配布済みのSpectral.htmlを使う場合、READMEはデスクトップChromeで開く手順を案内し、ローカルサーバー、アカウント、ホスト推論は不要としています。

## 実行条件

- Spectral.htmlにシーン、テクスチャマップ、GLSLが埋め込まれ、ダウンロード後はオフラインで利用できます。インポート形式は32バイトレコードの.splat、またはfloat32プロパティを持つ標準の非圧縮little-endian Gaussian PLY。上限は2,097,152 Gaussiansで、実際の上限はGPUメモリに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの「Download the offline editor」からSpectral.htmlを入手し、デスクトップChromeで開く。2. 画面下部でTableを選び、Scan、Clear、Lamp、Bowlで内蔵シーンを編集する。3. 材質名を選んで変更する。4. 3D brushから編集モードを選び、シーンをブラシで編集する。5. 外部シーンは.splatまたは対応するbinary little-endian Gaussian PLYを開くかドロップする。書き出しはヘッダーで.plyまたは.splatを選び、Exportをクリックする。

## 変更履歴

- 2026-12-22: 初回登録
