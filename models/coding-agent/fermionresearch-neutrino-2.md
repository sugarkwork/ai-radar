---
name: "Neutrino-2"
genre: "coding-agent"
url: "https://huggingface.co/FermionResearch/Neutrino-2"
model: "FermionResearch/Neutrino-2"
license: "other"
downloads: 0
likes: 121
created: "2026-12-23"
updated: "2026-12-24"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2135840229189955905"]
fetched_at: "2026-12-24T10:53:20.241759+00:00"
---

# Neutrino-2

## 出来ること

- 作者は、26.4Bパラメータのreasoningモデルとして公開し、チャットやOpenAI互換APIでの利用を案内しています。付属ランタイムからColliderエージェントを使う手順も掲載されています。

## 目的・背景

- 作者は、Inkling-2-Miniを基に重みを圧縮したモデルとして説明し、モデルカード記載の9ベンチマーク比較で元モデルの平均スコアの98.8%を保持したと報告しています。この数値は作者による評価結果であり、独立した実測ではありません。

## 収録ファイル

- モデルカードにはApple silicon向けneutrino-2-mac.weights、NVIDIA GPU向けneutrino-2-server.weights、chat_template.jinja、tokenizer.json、config.json、WEIGHTS_MANIFEST.jsonが掲載されています。推測デコード用のheadは別のNeutrino-2-Draftリポジトリに案内されています。

## 実行条件

- モデルカードでは、Apple silicon MacはmacOS 26以降、NVIDIA GPUはLinux x86_64またはWindows 10/11でTuring世代以降かつGPUメモリ8GB以上と記載されています。Windowsでは事前にCUDA版PyTorchをインストールする手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の基本手順は `pip install -U fermion-research` の後に `fermion chat neutrino-2` を実行するものです。ローカルAPIは `fermion serve neutrino-2` で起動でき、Colliderの起動例も同カードに掲載されています。

## 変更履歴

- 2026-12-24: 初回登録
