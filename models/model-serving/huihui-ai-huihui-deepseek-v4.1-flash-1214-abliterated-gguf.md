---
name: "Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF"
genre: "model-serving"
url: "https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF"
model: "huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF"
license: "mit"
downloads: 21807
likes: 36
created: "2026-12-22"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "必要メモリや対応ハードウェア、拒否低減の程度、能力・品質の独立評価は確認できない。配布者は安全性フィルタが大幅に弱まったと説明しており、出力内容の確認が必要。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2136271054322668024"]
fetched_at: "2026-12-25T19:01:48+00:00"
---

# Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF

## 出来ること

- 配布者は、DeepSeek-V4.1-Flash-1214をabliterationで加工し、拒否を減らしたGGUFモデルとして説明している。拒否低減の程度や能力・品質の独立評価は確認できない。

## 目的・背景

- モデルカードによると、TransformerLensを使わずにLLMから拒否を取り除く概念実証の粗い実装。レイヤー8〜28（0始まり）のみを加工し、expert部分は加工していない。

## 収録ファイル

- GGUF量子化ファイルを収録。モデルカードの実行例ではUnsloth UD-IQ1_Mの分割ファイルを指定している。量子化ごとの全ファイル構成は配布ページで確認すること。

## 実行条件

- モデルカードは最新のllama.cppを使うよう案内し、llama-cliの起動例としてコンテキスト長262144を指定している。必要メモリや対応ハードウェアの明示は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `llama-cli -m huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-abliterated-GGUF/unsloth/UD-IQ1_M/DeepSeek-V4.1-Flash-1214-UD-IQ1_M-00001-of-00005.gguf -c 262144`。分割GGUF一式を揃え、最新のllama.cppで利用する。

## 変更履歴

- 2026-12-25: 初回登録
