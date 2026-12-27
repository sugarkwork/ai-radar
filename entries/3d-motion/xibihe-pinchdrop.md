---
name: "PinchDrop"
genre: "3d-motion"
url: "https://github.com/xibihe/PinchDrop"
repo: "xibihe/PinchDrop"
license: "unknown"
stars: 125
language: "Swift"
created: "2026-11-20"
updated: "2026-11-21"
forks: 10
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 63643
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立した実機検証をしていません。コードと文書はPolyForm Noncommercial 1.0.0。写真作品と対応素材はPinchDropでの非商用利用条件で同梱され、商用利用または作品単体の再利用は作者への問い合わせが必要です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131192252307214657"]
fetched_at: "2026-12-27T22:21:52.867074+00:00"
---

# PinchDrop

## 出来ること

- iPhoneなどに表示した写真をVision Proで認識し、対応するGaussianシーンをローカル描画します。右手のピンチと手を開く操作でシーンを表示します。プロジェクトには写真と準備済みシーンの組が4つ含まれます。

## 目的・背景

- 写真と対応するGaussianシーンを組にして、写真を手がかりにVision Proでシーンを表示するプロジェクトです。READMEによると、写真追加時のAI学習、クラウド認識、ピンチ中のファイル転送は不要です。

## 依存関係

- READMEの手順では、Vision Pro向けビルドにXcodeとvisionOS 26 SDKを使用します。写真からシーンを作る場合、作者はApple silicon Mac用のPhotoSplat 3Dを紹介しています。既存のGaussian PLYと対応写真があれば生成工程を省略できます。

## 実行条件

- Macで `Vision/PinchDrop.xcodeproj` を開き、visionOS 26 SDKでビルドします。手の操作にはvisionOS 26以降のVision Pro、Developer Mode、署名設定が必要です。Mac上のプレビューも可能です。

対応言語: アプリ、デスクトッププレビュー、スマートフォン用ギャラリーのUIは英語と中国語。（出典: https://github.com/xibihe/PinchDrop）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得して `Vision/PinchDrop.xcodeproj` をXcodeで開きます。
2. Vision Proで試す場合はPinchDropターゲットの署名とBundle Identifierを設定して実行します。
3. シーンを選び、対応する写真をスマートフォンに全体表示します。ヘッドセットでworld sensingとhand trackingを許可し、「Pick up from phone」を選びます。
4. 四隅のマーカーを写真に合わせ、右手でピンチして粒子が手のひらに集まったら手を開きます。
5. 自分の素材を追加する場合は、写真と対応モデルを用意し、リポジトリ内で `python3 Tools/add_scene.py "MyPhoto.jpg" "World.sog" --id my-trip --title "My Trip"` を実行します。印字されたPhone photoをスマートフォンに表示し、Xcodeから再実行します。

## 変更履歴

- 2026-12-27: 初回登録
