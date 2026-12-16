---
name: "Diffusers.js"
genre: "image-gen"
url: "https://github.com/huggingface/diffusers.js"
repo: "huggingface/diffusers.js"
license: "Apache-2.0"
stars: 104
language: "TypeScript"
created: "2023-05-23"
updated: "2026-12-15"
forks: 12
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 416
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べるDreamLiteおよびFLUX.3 Kleinの速度比較、モデル重みの容量、初回実行後のキャッシュ挙動、プライバシー・オフライン利用に関する効果は、添付の公式READMEでは確認できていない。ブラウザーでの利用にはHTTPSまたはlocalhost、WebGPU対応ブラウザーが必要で、初回に数GBの重みをダウンロードする場合がある。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ll685998568638/status/2133125520070263215"]
fetched_at: "2026-12-16T15:09:28.847352+00:00"
---

# Diffusers.js

## 出来ること

- 公式READMEによると、Diffusers.jsはHugging Face DiffusersのAPIをJavaScriptで提供し、WebGPUを使ってブラウザー内で拡散モデルを実行する。対応例として、FLUX.2 Klein、DreamLite Mobile、Ideogram 4.6による画像生成、Qwen-Image 2.1による画像生成・編集、Wan 2.1による動画生成、ACE-Step 1.5による音楽生成、Kandinsky ImageSRによる画像拡大が挙げられている。

## 目的・背景

- 公式READMEは、WebGPUカーネルを用いてHugging Face DiffusersのAPIをJavaScriptで利用するライブラリと説明している。投稿者はブラウザー内で画像・短動画・音楽を生成でき、Python版と同等以上の速度になるモデルが多いと述べているが、速度の独立検証は確認できていない。

## 依存関係

- 公式READMEでは、WebGPU対応ブラウザー、Hugging Face Hubから取得するモデル重みとカーネルが示されている。開発環境にはNode.js 22.14以降が必要。モデルやアダプターごとに個別のライセンスがある。

## 実行条件

- ブラウザーで利用する場合、HTTPSまたはlocalhostでアプリを配信し、ブラウザーでWebGPUを有効にする。モデル読み込み前にDiffusionPipeline.checkAvailability(model)で対応状況を確認できる。初回実行時には数GBの重みをダウンロードする場合がある。

対応言語: プロンプトに利用できる自然言語の対応範囲はREADMEに記載がなく不明。（出典: https://github.com/huggingface/diffusers.js）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartでは、まず `npm install --save-exact @huggingface/diffusers@preview` で導入する。JavaScriptから `DiffusionPipeline` と `Generator` を読み込み、`DiffusionPipeline.from_pretrained(model)` でチェックポイントをロードしてから、パイプラインにプロンプトと幅・高さを渡して実行する。利用後は `await pipe.dispose()` でGPUメモリを解放する。READMEの例では、モデルIDに `prism-ml/bonsai-image-ternary-4B-mlx-2bit` を指定している。

## 変更履歴

- 2026-12-16: 初回登録
