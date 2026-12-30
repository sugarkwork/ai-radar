---
name: "Hy4-flash Uncensored GGUF"
genre: "model-serving"
url: "https://huggingface.co/alesha-pro/Hy4-flash-Uncensored-GGUF"
model: "alesha-pro/Hy4-flash-Uncensored-GGUF"
license: "other"
downloads: 50668
likes: 43
created: "2026-11-19"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "配布者はこのページをlegacy Hy4.0 packとし、新しいHy4.1 packを案内している。性能・拒否数・必要メモリなどは配布者の報告で、独立検証は未確認。技術文書ではRTX 3090のみで試験したと記載されており、他環境での再現性は不明。"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/AIExplorerTim/status/2125829660537942299"]
fetched_at: "2026-12-30T19:20:01+00:00"
---

# Hy4-flash Uncensored GGUF

## 出来ること

- 配布者の説明では、Tencent Hy4-flashをGGUF量子化したモデルで、画像入力と最大262144トークンのコンテキストに対応し、拒否方向ベクトルを設定で有効化できる。これらの機能説明および性能・効果は配布者の記述で、独立検証は未確認。

## 目的・背景

- 作者は、標準llama.cppでは読み込めないHy4-flashをProject Mayaの`hy4-flash`ブランチで実行するためのエンジンと手順を公開している。配布者はこのページをlegacy Hy4.0 packと位置付け、新しいHy4.1 packを案内している。

## 収録ファイル

- 配布ページにはQ3_KまたはIQ2_XXSの2分割GGUF一式（各セット約150 GB／115 GB）、Vision用mmproj、拒否方向ベクトル、設定・tokenizer・routing profile・ツール類が掲載されている。ライセンスはTencent Hy License, Version 1.0と表示され、配布者は大規模Model-as-a-Service事業に追加条件があると記載している。詳細は配布ページ内のLICENSEを参照。

## 実行条件

- 作者の技術文書はLinux、CUDA 12.8、RTX 30シリーズをビルド手順の前提として示し、試験環境をRTX 3090と記載している。必要RAMは構成により異なり、同文書ではIQ2とNVMe Engramを使う1 GPU構成について45 GiBと報告している。いずれも作者の記述で、別環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の技術文書にはProject Mayaの`hy4-flash`ブランチ取得、CMake/Ninja/CUDAによるビルド、量子化ファイルの取得、構成に合うJSON設定の選択、`python -m serve.server`による起動手順がある。Q3_KまたはIQ2_XXSの2分割セットを設定し、拒否方向ベクトルを使う場合は`HY4F_ABLATE`を設定する。これは作者が公開した手順の紹介であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-30: 初回登録
