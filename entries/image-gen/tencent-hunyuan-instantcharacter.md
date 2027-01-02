---
name: "InstantCharacter"
genre: "image-gen"
url: "https://github.com/Tencent-Hunyuan/InstantCharacter"
repo: "Tencent-Hunyuan/InstantCharacter"
license: "unknown"
stars: 1045
language: "Python"
created: "2025-04-16"
updated: "2025-05-14"
forks: 96
open_issues: 36
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23529
archived: false
flags: ["unverified"]
risk_notes: "READMEでは動物キャラクターは比較的不安定と記載。リポジトリのライセンスはGitHub APIで不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RealMarvelX/status/2138675955216335111"]
fetched_at: "2027-01-02T06:15:49.724170+00:00"
---

# InstantCharacter

## 出来ること

- 単一の参照画像から、キャラクターの特徴を保った画像生成を行う手法。READMEは複数の下流タスクへの対応を説明し、FLUX.1-devを使う推論例と、スタイルLoRAを適用する例を掲載している。投稿者は異なるシーンでキャラクターの一貫性を保つ用途として紹介している。

## 目的・背景

- READMEによると、InstantCharacterは追加学習を必要としないキャラクター保持生成の手法。Tencent HunyuanとInstantX Teamの著者らによる技術報告を掲載している。

## 依存関係

- READMEの使用例ではPyTorch、PIL、Transformers、Accelerate、Diffusersを利用し、FLUX.1-dev、SigLIP、DINOv2のモデルを読み込む。

## 実行条件

- READMEの例はCUDAへパイプラインを移し、bfloat16で読み込む。2025-05-14の更新告知では、offload推論が22GB未満のVRAMで動作すると記載されている。これはREADME中の作者による説明で、独立した実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython例に従い、ベースモデルと画像エンコーダーを読み込み、参照画像をRGBで開いて`InstantCharacterFluxPipeline`へ渡す。プロンプト、推論ステップ数、guidance scale、subject scale、seedを指定して生成画像を保存する。スタイルを付ける場合はLoRAを用意し、`with_style_lora`へLoRAのパスとtriggerを渡す。

## 変更履歴

- 2027-01-02: 初回登録
