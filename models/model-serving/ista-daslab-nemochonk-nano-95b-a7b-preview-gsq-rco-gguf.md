---
name: "NemoChonk Nano 95B-A7B Preview GSQ-RCO GGUF"
genre: "model-serving"
url: "https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF"
model: "ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF"
license: "other"
downloads: 114542
likes: 177
created: "2026-12-24"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "ベンチマーク値は配布者による評価です。Terminal-Bench 2.1とDeepSWE 1.1は各モデル1回の実行で、小差はノイズの可能性があるとカードに記載されています。小さい2ビルドはエージェント系ベンチマークでベースモデルを下回る結果も報告されています。GPU配置時の重み容量に加えてコンテキスト用メモリが必要です。重みの利用はMistral 5 Ecosystem Open-Weight Licenseに従い、Model-as-a-Service事業者や一定規模を超える企業には追加のライセンス条件があります。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136327081436828049"]
fetched_at: "2026-12-25T21:29:55Z"
---

# NemoChonk Nano 95B-A7B Preview GSQ-RCO GGUF

## 出来ること

- NemoChonk Nanoの重みを5種類のサイズ・精度構成のGGUFとして利用できます。モデルカードは画像入力と1Mトークンのコンテキスト窓を記載し、llama.cpp、Docker、vLLMなどでの利用手順を掲載しています。画像入力には別ファイルのビジョンプロジェクターが必要です。

## 目的・背景

- モデルカードによると、GSQはGumbel-Softmax緩和を使って座標ごとの格子割り当てとグループ単位のスケールを学習する事後量子化法です。RCOはサイズ予算に合わせてテンソルごとに量子化形式を割り当てます。これらを組み合わせ、標準的なGGUF形式で配布しています。

## 収録ファイル

- 主モデルはIQ3_S（39.97 GB、3.25 bpw）、IQ3_XXS（37.01 GB、3.00 bpw）、IQ2_S（34.05 GB、2.75 bpw）、IQ2_XS（31.09 GB、2.50 bpw）、IQ2_XXS（28.14 GB、2.25 bpw）の5種類です。別途、画像入力用のmmproj GGUFと投機的デコーディング用のMTP GGUFがあります。

## 実行条件

- モデルカードのllama.cpp例では、GPU配置する重みの容量はIQ3_Sで38.34 GB、IQ3_XXSで35.38 GB、IQ2_Sで32.42 GB、IQ2_XSで29.46 GB、IQ2_XXSで26.51 GBです。トークン埋め込み1.61 GBはシステムメモリに置かれ、コンテキスト用メモリは別途必要です。モデルカードはNemoChonk対応版のllama.cppが必要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、llama.cppで `llama serve -hf ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF:IQ2_S` を実行してローカルサーバーを起動する例があります。対話CLIには `llama cli -hf ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF:IQ2_S` を使用します。DockerとvLLMの利用例も掲載されています。

## 変更履歴

- 2026-12-25: 初回登録
