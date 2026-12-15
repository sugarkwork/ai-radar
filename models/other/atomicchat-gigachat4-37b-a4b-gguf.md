---
name: "GigaChat4-37B-A4B-GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/GigaChat4-37B-A4B-GGUF"
model: "AtomicChat/GigaChat4-37B-A4B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "日本語対応の範囲は一次資料で確認できず不明。モデルカードは多言語会話を説明し、タグにはRussianとEnglishがあるが、日本語対応の明記は確認できない。GGUF配布ページに記載の利用条件は個人向け非商用ライセンス。実用・再現性は独立検証していない。"
downloads: 9416
likes: 8
created: "2026-11-26"
updated: "2026-11-27"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2126662392025170423"]
fetched_at: "2026-12-15T08:28:39Z"
---

# GigaChat4-37B-A4B-GGUF

## 出来ること

- GGUF形式のGigaChat 4 37B-A4Bをローカルで推論するための配布物。配布者はQ4_K_M、Q6_K、Q8_0のGGUFを掲載し、Q4_K_Mは23.25 GBと記載。公式モデルカードによると、37B総パラメータ・1トークンあたり4BアクティブのMoEモデルで、最大1,048,576トークンのコンテキストと、同一モデル内でのinstant/reasoningモード切り替えに対応する。性能値はSberによる評価結果であり独立実測ではない。

## 目的・背景

- Sber開発のGigaChat 4 37B-A4BをGGUFで利用したい場合のモデル配布ページ。AtomicChatはGigaが作成した元のGGUFファイルをミラーし、独自量子化と評価も掲載していると説明している。

## 収録ファイル

- 配布ページに記載されたGiga作成のGGUFはQ4_K_M（23.25 GB）、Q6_K（31.48 GB）、Q8_0（40.74 GB）。AtomicChat作成の追加量子化ファイルやキャリブレーション行列も掲載される。

## 実行条件

- 配布ページの例ではllama.cppをmacOS/Linuxでインストールスクリプトまたはソースビルドから導入し、WindowsではWinGetを使用する。Q4_K_Mを指定した`llama serve -hf AtomicChat/GigaChat4-37B-A4B-GGUF:Q4_K_M`でローカルサーバー、`llama cli -hf AtomicChat/GigaChat4-37B-A4B-GGUF:Q4_K_M`でCLI推論を起動する例がある。必要な実メモリや構成ごとの性能はこのGGUFページの記載だけでは確定できない。

対応言語: モデルカードは多言語会話をサポートすると説明し、Hugging Face上のタグにRussianとEnglishを表示。対応言語の網羅リストは確認できない。（出典: https://huggingface.co/ai-sage/GigaChat4-37B-A4B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例では、インストール後に`llama serve -hf AtomicChat/GigaChat4-37B-A4B-GGUF:Q4_K_M`を実行してローカルのOpenAI互換サーバーを起動する。または`llama cli -hf AtomicChat/GigaChat4-37B-A4B-GGUF:Q4_K_M`を実行して端末から推論する。これは配布ページ記載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
