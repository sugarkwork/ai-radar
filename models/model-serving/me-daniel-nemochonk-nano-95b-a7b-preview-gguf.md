---
name: "NemoChonk-Nano-95B-A7B-Preview-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Me-Daniel/NemoChonk-Nano-95B-A7B-Preview-GGUF"
model: "Me-Daniel/NemoChonk-Nano-95B-A7B-Preview-GGUF"
license: "other"
downloads: 74907
likes: 8
created: "2026-12-17"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "評価値とメモリ値は配布者が記載した特定条件での結果で、一般的な実課題や別環境での結果を保証しません。モデルカードにはテキスト専用とあり、vision projectorとmulti-token-prediction headは含まれないと記載されています。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ren_ai_coach/status/2135524701619327309"]
fetched_at: "2026-12-23T00:06:24Z"
---

# NemoChonk-Nano-95B-A7B-Preview-GGUF

## 出来ること

- Mistral 5 Nano PreviewをGGUF形式でローカル推論に使うための配布物です。配布者は95BパラメータのMoEモデルで、1トークンあたり6.7Bがactiveと説明しています。配布ページにはllama.cppのserverまたはCLIから使う手順があります。テキスト専用と記載されています。

## 目的・背景

- 配布者は複数の量子化ファイルを提供し、元モデルとのKL divergenceおよびGSM8K、IFEval等の比較値を掲載しています。掲載値は配布者による特定条件の評価です。

## 収録ファイル

- ページのファイル名は26.8 GB（IQ2_XXS）、30.7 GB（Q2_K）、36.3 GB（IQ3_XXS）、41.4 GB（Q3_K_S）です。配布者によると、後ろ3つは改良後の実ディスクサイズがそれぞれ30.3 GB、35.7 GB、41.1 GBです。

## 実行条件

- 配布者はmainline llama.cpp release b13445以降を案内しています。GPUメモリの表は32Kおよび128Kコンテキストの値を示し、NVIDIAの測定条件としてllama.cpp b13448、RTX PRO 6000、全レイヤーGPU配置、F16 cacheを記載しています。MacではGPUに割り当てられるメモリ上限に注意が必要です。ページにMistral 5 Ecosystem Open-Weight Licenseと表示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例は `llama serve -hf Me-Daniel/NemoChonk-Nano-95B-A7B-Preview-GGUF:IQ2_XXS` または `llama cli -hf Me-Daniel/NemoChonk-Nano-95B-A7B-Preview-GGUF:IQ2_XXS` です。macOS/Linux、WindowsのWinGet、ソースビルドの手順も掲載されています。実機での動作はこの確認では検証していません。

## 変更履歴

- 2026-12-23: 初回登録
