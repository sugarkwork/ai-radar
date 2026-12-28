---
name: "MAGI-2"
genre: "video-gen"
url: "https://huggingface.co/sand-ai/MAGI-2"
model: "sand-ai/MAGI-2"
license: "other"
downloads: 0
likes: 167
created: "2026-12-20"
updated: "2026-12-28"
flags: ["unverified"]
risk_notes: "重みの利用条件はMAGI Model Community License Agreement v1.0に従い、商用利用には別途書面による許諾が必要とモデルカードに記載。推論コードは別リポジトリにあり、重みだけでは実行できない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2137656923176767621"]
fetched_at: "2026-12-28T22:26:33Z"
---

# MAGI-2

## 出来ること

- テキストから動画を生成するほか、プロンプトと最初のフレーム画像を使う生成、画像・動画・音声を参照素材にする生成に対応するとモデルカードは説明している。映像と音声を一度に生成し、出力は540pまたは720p、25または12.5fps、ステレオ44.1kHz音声。サンプリングは16ステップで、classifier-free guidanceを使わない構成とされる。

## 目的・背景

- Sand AIが公開した音声・動画生成モデル。モデルカード記載の規模は総482Bパラメータ、トークンごとのアクティブ部分は約27B。

## 収録ファイル

- このリポジトリには拡散Transformerの重み（bf16で約965GB）と音声潜在表現の正規化統計が含まれる。テキストエンコーダー、動画VAE、音声VAE、動画デコーダーは別リポジトリ由来で、このリポジトリには含まれない。

## 実行条件

- モデルカードによると推論には約240GBメモリのGPUが8基必要で、各GPUのTransformer使用量は約146GB、ピーク約195GB。80GBまたは141GBのGPUでは重みを保持できないと記載されている。推論コードはSandAI-org/MAGI-2に分離されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、推論コード側の環境に必要な各モデル部品を配置し、torchrunで8プロセスを起動して画像とプロンプトを渡す。画像からの生成例は `torchrun --nproc_per_node=8 inference/pipeline/entry.py --image assets/sample_000.jpeg --prompt-file assets/sample_000.txt --output output/`。

## 変更履歴

- 2026-12-28: 初回登録
