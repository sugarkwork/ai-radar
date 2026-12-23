---
name: "Meshroom の新機能を開発者が話す解説動画、プラグインを画面から入れる管理画面、動く人物を外して追うカメラトラッキング、3DGS と SAM 3 のマスクまで（23分・フランス語）"
genre: "3d-motion"
url: "https://vfx-desk.com/articles/yt-nse65ynqvz4"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事は自動翻訳字幕に基づく講演要約。SAM 3 と Cryptomatte の連携がどの配布版に含まれるか、人物 ID の追跡精度、LiDAR 追加による改善幅は未確認。公式開発版マニュアルでは LiDAR 対応は実験的とされる。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135419043566002205"]
fetched_at: "2026-12-23T22:12:50.297251+00:00"
---

# Meshroom の新機能を開発者が話す解説動画、プラグインを画面から入れる管理画面、動く人物を外して追うカメラトラッキング、3DGS と SAM 3 のマスクまで（23分・フランス語）

## テーマ

- Meshroom のプラグイン管理、カメラトラッキング、3D Gaussian Splatting、SAM 3 を使う画像の領域分割を紹介する講演の日本語要約。VFX のカメラ解析やマスク作成を検討する際の資料。

## 著者の主張

- VFX DESK は講演者の説明として、動く人物をマスクして背景を使ったカメラ推定を行い、現場の LiDAR を追加すると位置ずれが減ったと紹介している。SAM 3 の文字指定からマスクと Cryptomatte を作り、人と帽子の指定を関連付ける例も報告している。

## 裏取り・注意点

- 公式開発版マニュアルでは、Plugin Manager の更新ボタンで一覧を取得し、対象を選んで Install または Update を押した後、Meshroom を再起動する。LiDAR を使う手順には、LiDAR メッシュ上の対応点を一部のフレームに指定して全ショットを追跡する方式がある。README はノードによる処理とローカル・分散実行を説明している。講演の精度改善や制作事例は独立実測していない。記事の記述と開発版資料を正式版の仕様として一括して扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事 https://vfx-desk.com/articles/yt-nse65ynqvz4
公式 README https://github.com/alicevision/Meshroom/blob/develop/README.md
プラグイン管理 https://meshroom-manual.readthedocs.io/en/latest/user-guide/plugins.html
LiDAR https://meshroom-manual.readthedocs.io/en/latest/pipelines/lidar.html
カメラ追跡 https://meshroom-manual.readthedocs.io/en/latest/pipelines/camera-tracking.html
ライセンス https://github.com/alicevision/Meshroom/blob/develop/LICENSE-MPL2.md

## 変更履歴

- 2026-12-23: 初回登録
