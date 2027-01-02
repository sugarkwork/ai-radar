---
name: "Bienenelfe-Mini-GGUF"
genre: "other"
url: "https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-GGUF"
model: "Aleph-Alpha/Bienenelfe-Mini-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Q6_Kの重みサイズは10.8 GB。投稿の4K時VRAM推算は公式資料で確認できる実測値ではなく、必要VRAMはこの資料だけでは確定できない。"
downloads: 26198
likes: 31
created: "2026-12-10"
updated: "2026-12-18"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2137334236101128312"]
fetched_at: "2027-01-02T00:30:32Z"
---

# Bienenelfe-Mini-GGUF

## 出来ること

- Aleph Alphaが公開するBienenelfe-MiniのGGUF量子化版。公式カードではQ6_Kのサイズを10.8 GBと記載し、量子化別の評価差分を掲載している。評価は量子化重みをBF16に戻して行われたもので、llama.cppの推論性能を測定した結果ではない。

## 目的・背景

- 公式カードは言語モデル研究用途を意図すると説明し、AIシステムへの統合、市場投入・稼働・production用途やその他のdeployment、意思決定支援システムの構成要素としての利用を避けるよう明記している。投稿の4K時VRAM推算は独立実測ではない。

## 収録ファイル

- GGUF量子化モデルと設定ファイル。リポジトリのライセンス表示はApache-2.0。公式カードは、このライセンスの適用範囲をリポジトリ内の量子化物と設定ファイルに限り、モデル本体のコード、アーキテクチャ、パラメータ設定、学習方法などは対象外としている。

## 実行条件

- 公式カードにはllama.cppのmacOS/Linux向けインストールスクリプト、Windows向けwinget、ソースビルドの手順がある。Q6_Kのモデルサイズは10.8 GB。必要VRAMはコンテキスト長や実行環境を含めて公式資料から確定できない。

対応言語: モデルカードのタグと量子化評価表で英語・ドイツ語を確認。これ以外の対応範囲は確認できない。（出典: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-GGUF）
日本語対応: 日本語対応を明記する根拠は確認できず、対応・非対応は不明。（出典: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-GGUF）

## 使い方

- 公式カードのllama.cpp例は、温度1.0、top-p 0.99、top-k 128を指定して`llama-server --temp 1.0 --top-p 0.99 --top-k 128 -hf Aleph-Alpha/Bienenelfe-Mini-GGUF:Q4_K_M`で起動する。一般的な導入例にはQ4_K_Mを指定した`llama serve`と`llama cli`のコマンドも掲載されている。

## 変更履歴

- 2027-01-02: 初回登録
