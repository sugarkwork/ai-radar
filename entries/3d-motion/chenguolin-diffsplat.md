---
name: "DiffSplat"
genre: "3d-motion"
url: "https://github.com/chenguolin/DiffSplat"
repo: "chenguolin/DiffSplat"
license: "MIT"
stars: 557
language: "Python"
created: "2025-01-28"
updated: "2026-03-19"
forks: 35
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 106288
archived: false
flags: ["unverified"]
risk_notes: "生成時間「1〜2秒」はREADME上の説明で、独立した実測値ではありません。学習には独自データ読み込み処理の実装が必要です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130958204045848693"]
fetched_at: "2026-12-28T02:51:52.131677+00:00"
---

# DiffSplat

## 出来ること

- 公式実装は、テキストプロンプトと単一視点画像から3D Gaussian Splatsを生成します。テキスト条件・画像条件のほか、深度・法線・Canny条件のControlNetモデルがREADMEに掲載されています。生成物は投稿者の説明ではPLY形式で保存できますが、この形式の説明は提示されたREADME本文内では確認できません。

## 目的・背景

- 論文「DiffSplat: Repurposing Image Diffusion Models for Scalable Gaussian Splat Generation」の公式実装として公開されています。画像拡散モデルを微調整してGaussian Splat生成に利用する手法です。

## 依存関係

- READMEのインストール手順はリポジトリをcloneし、`bash settings/setup.sh`を実行するものです。PyTorchの版はCUDA環境に応じてsetup.sh内で変更する場合があると記載されています。推論時にはCLIP、T5、画像VAEなどのモデルがHugging Faceのキャッシュへ自動ダウンロードされます。

## 実行条件

- 推論用の事前学習済みモデルはHugging Faceで公開されています。READMEは推論手順として`python3 download_ckpt.py --model_type [MODEL_TYPE] [--image_cond]`を示し、モデル種別に`sd15`、`pas`、`sd35m`、`depth`などを挙げています。学習データは内部HDFSに保存されているため、学習コードはローカルでそのまま実行できず、利用者が独自のデータ読み込み処理を実装する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして`cd DiffSplat`、`bash settings/setup.sh`を実行します。続いてREADMEの推論手順に従い、`python3 download_ckpt.py --model_type [MODEL_TYPE] [--image_cond]`でモデルを取得します。実際の生成コマンドの詳細は提示されたREADME本文の末尾以降にあり、ここでは確認できません。

## 変更履歴

- 2026-12-28: 初回登録
