---
name: "NemoChonk Nano 95B A7B Preview GSQ-RCO GGUF (Mistral 5 Nano Preview)"
genre: "model-serving"
url: "https://huggingface.co/Xylolabs/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF"
model: "Xylolabs/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF"
license: "other"
downloads: 113540
likes: 12
created: "2026-12-18"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "投稿のTop-1一致率98.24%は配布ページの98.23%と一致しない。投稿の8K・64GB向けVRAM推算は配布ページで確認できず、配布ページのハードウェア表はMXFP4_MOEについて80GB以上を示す。8K時の必要VRAMと64GB構成での実行可否は未確認。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136974720771805564"]
fetched_at: "2027-01-02T00:31:54.913372+00:00"
---

# NemoChonk Nano 95B A7B Preview GSQ-RCO GGUF (Mistral 5 Nano Preview)

## 出来ること

- 配布者は、Mistral 5 Nano Previewを元にしたllama.cpp向け混合精度GGUFを配布している。ページ記載の対象モデル仕様は総95.2B・アクティブ6.7Bパラメータで、テキストと画像を入力しテキストを出力する。複数の量子化ファイルがあり、ページの比較表ではMXFP4_MOE版は53.383 GB、参照モデルに対する平均Top-1一致率は98.23%と報告されている。これは配布者の評価値であり、独立した実測ではない。

## 目的・背景

- モデルカードは、モデルをllama.cppで利用するための混合精度GGUFとして説明している。対象の元モデルはMistral 5 Nano Preview。

## 収録ファイル

- 複数のGGUF量子化ファイルを掲載。MXFP4_MOEは2ファイルに分割され、配布者は最初のファイルをllama.cppに指定するよう案内している。

## 実行条件

- 配布者の手順ではllama.cpp b13445以降を使用する。MXFP4_MOEのハードウェア表記は80 GB（H100）以上、コンテキスト256K。これはページ記載の構成であり、投稿の8K・64GB推算を裏付けるものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ページ記載の例: `hf download Xylolabs/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_XXS.gguf --local-dir .` に続けて、`llama-server -m NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-IQ3_XXS.gguf -ngl 99 -fa on -c 8192` を実行する。ページはチャットテンプレートが各ファイルに含まれると説明している。

## 変更履歴

- 2027-01-02: 初回登録
