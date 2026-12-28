---
name: "McNiiby/Inkling-2-Mini-IQ3_QT-GGUF"
genre: "model-serving"
url: "https://huggingface.co/McNiiby/Inkling-2-Mini-IQ3_QT-GGUF"
model: "McNiiby/Inkling-2-Mini-IQ3_QT-GGUF"
license: "apache-2.0"
downloads: 1183
likes: 0
created: "2026-11-23"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "対象のHugging Faceページは取得できず、配布ファイル一覧や当該リポジトリのライセンス表記を直接確認できていない。フォークREADME記載の性能値は作者の報告で、独立実測ではない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125546107409137937"]
fetched_at: "2026-12-28T21:26:49Z"
---

# McNiiby/Inkling-2-Mini-IQ3_QT-GGUF

## 出来ること

- Inkling 2 Mini向けのIQ3_QT量子化GGUFを配布するモデルページ。作者のフォークREADMEによると、このGGUFは同フォークを必要とし、mainline llama.cppおよびstock ik_llama.cppでは読み込めない。

## 目的・背景

- 作者は、IQ3_QTという3-bit trellis量子化形式とInkling 2 Mini向けの推論実装を公開している。READMEにはWikiText-2での比較値とRTX 5070 Tiでの速度値があるが、いずれも作者の記載であり独立検証ではない。

## 収録ファイル

- フォークREADMEは対象Hugging Face配布物を「this fork’s GGUF」として参照し、量子化レシピを `docs/inkling/QUANT-RECIPE.md` に案内している。対象Hugging Faceページを取得できなかったため、具体的なファイル名・一覧・サイズは未確認。

## 実行条件

- フォークREADME記載のQuick startはLinux、CUDA 12.8以降。READMEはRTX 5070 Ti 16 GBでの測定を報告し、RTX 30/40向けビルドは実機未テストと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者READMEの例では、フォークをcloneし、CMakeで `GGML_CUDA=ON` と `IQ3_QT` を含むCUDA量子化型を指定してビルドした後、`llama-server` に `Inkling-2-Mini-IQ3_QT.gguf` を渡して起動する。READMEには長文脈用の `--swa-compress` や suffix speculation の例もある。

## 変更履歴

- 2026-12-28: 初回登録
