---
name: "Mochi Diffusion"
genre: "image-gen"
url: "https://github.com/MochiDiffusion/MochiDiffusion"
repo: "MochiDiffusion/MochiDiffusion"
license: "GPL-3.0"
stars: 7981
language: "Swift"
created: "2022-12-15"
updated: "2026-12-06"
forks: 363
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 105401
archived: false
flags: ["unverified"]
risk_notes: "投稿ではZ-Image Turbo対応と説明されているが、READMEではZ-Image Turboはテキストからの画像生成のみ対応し、入力画像・開始画像は使えないと記載。フル精度モデルは約32 GBで、24 GB未満のRAMでは実行に失敗する場合がある。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/dextune/status/2121875854133461402"]
fetched_at: "2026-12-18T02:12:51.573424+00:00"
---

# Mochi Diffusion

## 出来ること

- macOS上でローカル画像生成を行うネイティブアプリ。Core ML Stable Diffusion、FLUX.2 Klein、Z-Image Turboに対応し、Draw ThingsアプリまたはgRPCサーバー上のモデルも利用できる。生成PNGには設定が保存され、AUTOMATIC1111互換ツールやCivitaiへのアップロードで読み取れる。画像ギャラリーはインポート、保存、同期に対応する。

## 目的・背景

- AppleのCore ML Stable Diffusion実装と、FLUX.2 KleinおよびZ-Image Turboを実行するIrisパイプラインを使い、Mac上で画像を生成する。READMEではローカル生成とオフライン利用を特徴として説明している。

## 依存関係

- Core ML Stable DiffusionではCore ML形式に変換されたモデルが必要。FLUX.2 KleinとZ-Image Turboでは各モデルのファイル一式が必要。Draw Thingsサーバーを使う場合は、Draw Things側でgRPC APIサーバーとModel Browsingを有効にする。

## 実行条件

- Apple Silicon（M1以降）およびmacOS 15.6以降。ビルドにはXcode 27以降。Z-Image Turboの推奨フル精度モデルは約32 GBで、Irisは重みをディスクから読み込む最適化が未実装のため、RAM 24 GB未満のMacでは動作しない場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のモデル導入手順：1) 対応モデルをダウンロードまたはCore ML Stable Diffusionモデルを変換する。2) アプリのモデルフォルダにモデルを配置する。Stable Diffusionでは表示名のフォルダを作り、その中に変換済みモデルを置く。FLUX.2 Kleinではtext_encoder、tokenizer、transformer、vaeを配置する。Z-Image Turboではモデルファイルを含むサブフォルダを配置する。3) Draw Thingsを使う場合は、サーバー側でgRPC APIサーバーとModel Browsingを有効化し、アプリのSettings > GeneralでDraw Thingsを有効にしてホスト・ポートとTLS・共有シークレット設定を合わせる。

## 変更履歴

- 2026-12-18: 初回登録
