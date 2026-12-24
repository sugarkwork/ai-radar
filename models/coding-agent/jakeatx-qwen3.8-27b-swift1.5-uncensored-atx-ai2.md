---
name: "Swift 1.5 Qwen3.8-27B Uncensored, ATX AI2"
genre: "coding-agent"
url: "https://huggingface.co/jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2"
model: "jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2"
license: "other"
flags: ["unverified"]
risk_notes: "カードには10GBカード向け起動コマンドへの案内がある一方、このファイルで10GBおよび12GBのコマンドは未実行と明記されている。10GB環境での動作は確認されていない。"
downloads: 667
likes: 24
created: "2026-11-01"
updated: "2026-11-01"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123039897711763604"]
fetched_at: "2026-12-24T05:13:49Z"
---

# Swift 1.5 Qwen3.8-27B Uncensored, ATX AI2

## 出来ること

- Qwen3.8-27Bを基にしたSwift 1.5の非検閲・拒否抑制派生モデル。作者はコーディング、エージェント的調査、検索・読解形式の文章を含む評価を掲載している。GGUFにはテキストモデルとMTPドラフト層が含まれ、vision towerは含まれない。

## 目的・背景

- 作者は約2.3 bits per weightの量子化モデルとして公開し、従来の同作者版を置き換えるものと説明している。評価値は作者が記載した試験条件での報告であり、独立検証ではない。

## 収録ファイル

- 主なGGUFファイルは `qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2.gguf`。カード記載のサイズは9.14 GB。トークン埋め込み表はQ8_0でシステムRAM上に置かれると説明されている。

## 実行条件

- llamAmpere v0.6.2以降が必要。作者によれば、stock llama.cppおよびv0.6.1.1以前では読み込めない。llamAmpereはNVIDIA Ampere（RTX 30シリーズ）を対象とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにllama.cpp互換の `llama serve -hf jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2` と `llama cli -hf jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2` の例がある。ただし読み込みにはllamAmpere v0.6.2以降が必要。カード記載の10GB・12GB向けコマンドは、このファイルでは未実行。

## 変更履歴

- 2026-12-24: 初回登録
