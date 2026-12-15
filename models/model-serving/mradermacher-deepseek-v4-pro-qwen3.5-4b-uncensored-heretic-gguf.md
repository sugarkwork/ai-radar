---
name: "DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic-GGUF"
genre: "model-serving"
url: "https://huggingface.co/mradermacher/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic-GGUF"
model: "mradermacher/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic-GGUF"
license: "apache-2.0"
downloads: 674223
likes: 518
created: "2026-11-12"
updated: "2026-11-18"
flags: ["unverified"]
risk_notes: "投稿にあるPocketPal AIでの検索・ダウンロード手順、スマートフォンでの動作、オフライン利用はこのモデルカードで確認できず、未検証。必要なメモリや対応端末も不明。作者のモデルカードはこの配布物を「static quants」と記載し、モデルツリーではQwen3.5-4B系を基にした系譜を示している。投稿の「DeepSeek V4 Pro 4B」という呼び方だけでは元のDeepSeek V4 Proそのものとは確認できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/27_bishal/status/2130307405129101329"]
fetched_at: "2026-12-15T07:29:01.905004+00:00"
---

# DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic-GGUF

## 出来ること

- GGUF形式の量子化モデルをローカル推論に使う手順がモデルカードに掲載されている。llama.cppではローカルサーバー起動またはCLI推論の例があり、Ollama用の実行例もある。これらはカードに記載された利用方法であり、実機での動作確認結果ではない。

## 目的・背景

- 配布者は、このリポジトリをxtools-at/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-hereticの静的量子化版として説明している。モデルツリーにはQwen3.5-4B系からの派生関係が記載されている。

## 収録ファイル

- モデルカードの量子化一覧にはQ2_K、Q3_K各種、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K各種、Q6_K、Q8_0、F16およびmmproj補助ファイルが掲載されている。Q4_K_Mはカード上で2.78 GB。

## 実行条件

- モデルカードにはllama.cppのmacOS・Linux向けインストール例とWindows向けWinGet例があり、Q4_K_Mを指定したserveおよびcliコマンドが載っている。必要メモリ、対応スマートフォン、PocketPal AIとの互換性はカードから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例：Windowsでは `winget install llama.cpp` の後、`llama serve -hf mradermacher/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic-GGUF:Q4_K_M` でローカルサーバーを起動するか、`llama cli -hf mradermacher/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic-GGUF:Q4_K_M` でCLI推論する。投稿のPocketPal AI手順は投稿者の説明であり、モデルカード上の手順ではない。

## 変更履歴

- 2026-12-15: 初回登録
