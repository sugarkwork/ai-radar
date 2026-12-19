---
name: "Unsloth GLM-5.3-Flash-GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/GLM-5.3-Flash-GGUF"
model: "unsloth/GLM-5.3-Flash-GGUF"
license: "mit"
downloads: 935472
likes: 556
created: "2026-08-26"
updated: "2026-10-05"
flags: ["unverified"]
risk_notes: "投稿本文は複数モデルのまとめであり、記載の「GLM-5.3-Flash（320B / 18B活性、原生多模态）」は対象ページでも320Bモデル・ネイティブマルチモーダルとして説明されるが、実用性能や投稿の「本地可跑」一般化は独立検証していない。量子化ファイルの容量が大きく、実行可能性は環境に依存する。投稿はQ4_K_Mを例示するが、対象ページに同名ファイルがあることは確認できず、ページにはUD-Q4_K_XLなど異なる表記がある。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:10:57Z"
---

# Unsloth GLM-5.3-Flash-GGUF

## 出来ること

- GLM-5.3-FlashのGGUF量子化モデルを配布するHugging Faceリポジトリ。モデルページは320Bパラメータと複数の量子化形式を掲載し、Unslothはネイティブマルチモーダルモデルとして紹介している。

## 目的・背景

- 投稿者は、複数の大規模モデルをローカル利用向けにまとめ、Hugging Face CLIで量子化ファイルを選んでダウンロードする手順を紹介している。投稿者のローカル利用・利便性に関する主張は独立実測ではない。

## 収録ファイル

- 対象ページには1-bit UD-IQ1_S（93.1 GB）から8-bit Q8_0（341 GB）、BF16（642 GB）などを掲載。モデルページの総パラメータ数は321Bと表示される。投稿にあるQ4_K_Mというファイル名は対象ページ上で確認できず、ページ記載の量子化名を参照すること。

## 実行条件

- モデルファイルは大容量で、必要なストレージやメモリ、実行可否は選択する量子化と実行環境に依存する。Unslothのページはllama.cpp PRまたはUnsloth Desktopの利用を案内している。実機での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 投稿者提示の一般的なダウンロード例：`hf download OWNER/REPO --include "*Q4_K_M*" --local-dir ./MODEL`。対象モデルで使う場合は`OWNER/REPO`を`unsloth/GLM-5.3-Flash-GGUF`に置き換え、includeパターンは対象ページに実在するファイル名に合わせる。Hugging Face公式CLI文書は`--include`を含めるファイルのglobパターン、`--local-dir`を保存先として説明している。

## 変更履歴

- 2026-12-19: 初回登録
