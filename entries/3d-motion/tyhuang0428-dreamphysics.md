---
name: "DreamPhysics"
genre: "3d-motion"
url: "https://github.com/tyhuang0428/DreamPhysics"
repo: "tyhuang0428/DreamPhysics"
license: "unknown"
stars: 235
language: "Python"
created: "2024-04-26"
updated: "2024-06-07"
forks: 10
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8996
archived: false
flags: ["unverified"]
risk_notes: "READMEでは対応範囲を柔軟体の衝突・回転とヤング率の最適化に限定し、物理特性の変化に伴うシミュレーションの不安定さを挙げています。ライセンスはリポジトリのREADMEで確認できず、measuredでもunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137126347562455145"]
fetched_at: "2026-12-27T16:37:56.435128+00:00"
---

# DreamPhysics

## 出来ること

- 既存の3D Gaussianモデルの物理パラメータを、動画拡散モデルの事前分布を使って最適化するデモです。READMEはテキストから動画を生成するModelScopeと、画像から動画を生成するStable Video Diffusionを使う実行方法を示しています。最適化対象はヤング率（E）です。

## 目的・背景

- 動的な3D Gaussiansの物理特性を動画拡散事前分布の蒸留で学習する研究実装です。READMEには、入力モデルや物理・ガイダンス設定を指定してシミュレーションを実行する例があります。

## 依存関係

- README記載の手順ではPython 3.9のconda環境、requirements.txt、gaussian-splattingサブモジュール、およびdiff-gaussian-rasterizationとsimple-knnのインストールが必要です。

## 実行条件

- READMEのQuick Startでは、既存の3D Gaussianモデル、物理設定ファイル、動画拡散モデル用設定ファイルを指定します。サンプルモデルと設定ファイルの配布先も案内されています。ヤング率Eは値を1e7分の1にスケールして扱い、例として1.0が1e7に相当すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、READMEのInstallationに従ってgaussian-splattingとPython依存関係を導入します。配布サンプルを使う場合はモデルと設定ファイルを用意し、テキスト条件ならms_simulation.py、画像条件ならsvd_simulation.pyをREADMEの例の形式で実行します。独自の事前学習済み3D Gaussianモデルも読み込めるとREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
