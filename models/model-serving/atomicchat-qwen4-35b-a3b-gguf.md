---
name: "AtomicChat Qwen4-35B-A3B GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Qwen4-35B-A3B-GGUF"
model: "AtomicChat/Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 866223
likes: 205
created: "2026-12-04"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "元投稿の2ファイル構成・数値は旧ビルドに関する記述。現在のREADMEでは、2026-12-15のNoMTP版はPLE同梱の単一ファイル、従来のMTP版は複数シャードで、IQ2_XSのサイズも24.23 GBから24.10 GBへ更新されている。利用する版ごとに配布ファイルと設定を確認すること。投稿者が報告した低メモリ時の速度・品質値は独立検証されていない。"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/MagNornsX/status/2133510019975127475"]
fetched_at: "2026-12-18T10:24:12.980813+00:00"
---

# AtomicChat Qwen4-35B-A3B GGUF

## 出来ること

- Qwen4-35B-A3BをGGUF形式でローカル推論に使える。公式READMEはllama.cpp、vLLM、Ollamaなどの利用例を掲載している。

## 目的・背景

- AtomicChatによるQwen4-35B-A3Bの量子化配布。低メモリ環境向けの選択肢として、作者はn-gram参照表を含むADビルドと、SSDからの遅延読み込みを紹介している。メモリ使用量・速度に関する値は作者側の測定報告。

## 収録ファイル

- 公式READMEによると、2026-12-15のNoMTPビルドはPLEを含む単一GGUF。従来のMTPビルドには複数シャード版があり、選んだ版の全シャードを同じフォルダーに置いて先頭シャードを読み込む。

## 実行条件

- Qwen4のプリトークナイザーを認識する新しいllama.cppビルドが必要。READMEはLinux上のH100でテキスト生成を確認したと記載し、古いb12722では語彙読み込みに失敗したとしている。記載されたテスト環境以外の動作は個別確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのNoMTP版の例では、Hugging Face CLIで対象GGUFを取得し、`llama-server -m <GGUFファイル> --jinja -c 4096 -np 1` で起動する。分割版では必要な全ファイルを同じフォルダーに置き、先頭シャードを指定する。低メモリ向け旧ビルドの投稿例では `--load-mode mmap --lazy-mode on` を指定しているが、対象版とllama.cppの対応状況を確認すること。

## 変更履歴

- 2026-12-18: 初回登録
