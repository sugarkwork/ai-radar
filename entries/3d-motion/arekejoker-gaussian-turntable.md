---
name: "Gaussian Turntable · 圣诞肖像"
genre: "3d-motion"
url: "https://github.com/Arekejoker/gaussian-turntable"
repo: "Arekejoker/gaussian-turntable"
license: "unknown"
stars: 51
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
forks: 8
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 77311
archived: false
flags: ["unverified"]
risk_notes: "作者の記載によると、プロジェクトコード、人物素材、訓練フレーム、動画、3DGSモデルには別途オープンソースまたは商用利用許諾がありません。再配布・商用利用の権利と上流モデルの利用条件は個別確認が必要です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ren_ai_coach/status/2137441202920173618"]
fetched_at: "2026-12-28T07:21:04.748787+00:00"
---

# Gaussian Turntable · 圣诞肖像

## 出来ること

- 一枚の全身画像から動画モデルで固定姿勢の周回フレームを生成し、前景マスクとカメラ姿勢を用意して3D Gaussian Splattingを学習、静的PLYとして書き出す手順とコードを公開しています。PLYをThree.jsとSparkで単一HTMLにまとめ、WebGL 2対応ブラウザでオフライン表示する手順もあります。README記載の本例は465,247個のガウス点を含み、配布PLYとHTMLビューア、入力フレーム等が案内されています。

## 目的・背景

- 一方向の定妆画像から推定した側面・背面を含む人物を、ブラウザ上で回転して見るための制作例です。READMEは、側面・背面の外観は動画モデルによる推定であり、真人スキャンや寸法測定の根拠にはならないと説明しています。姿勢は固定で骨格アニメーションはありません。

## 依存関係

- READMEの再現手順では、学習・再構成にCUDA版PyTorch、gsplat、FFmpegを使用します。粒子演出付き動画の作成にはPlaywrightも必要です。ウェブビューアはThree.js、Spark、fflateを使用し、関連ライセンスはviewer/に案内されています。

## 実行条件

- HTMLの編集・再出力はPython 3.12とNode.jsを使い、READMEでは学習環境不要とされています。既存フレームからの学習はCUDA版PyTorch等の環境が必要です。定妆画像から周回フレームを再生成するには、ローカルComfyUIとrecords/models.jsonに記載されたH3モデルおよび必要ノードが必要です。ブラウザ表示にはWebGL 2対応が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで、既存素材から再構成する例は `gh release download v1.1.0 -p orbit-124.zip -D release`、`npm ci`、`python3 tools/reconstruct.py all` の順に実行します。READMEによると、既存のマスクとカメラ記録を既定で使い、出力先は `work/reconstruction/export/` です。HTMLのみ作る場合は `model.ply` を取得し、`npm ci` の後に `python3 tools/export_html.py --output work/viewer.html` を実行します。

## 変更履歴

- 2026-12-28: 初回登録
