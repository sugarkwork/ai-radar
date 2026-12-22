---
name: "Qwen3.5-9B-MMFlash"
genre: "model-serving"
url: "https://huggingface.co/FSCCS/Qwen3.5-9B-MMFlash"
model: "FSCCS/Qwen3.5-9B-MMFlash"
license: "apache-2.0"
downloads: 157
likes: 3
created: "2026-11-08"
updated: "2026-11-17"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:12:29+00:00"
---

# Qwen3.5-9B-MMFlash

## 出来ること

- Qwen3.5-9Bの画像・テキスト入力に対する投機的デコード用ドラフトモデル。対象モデルと組み合わせて使用する。

## 目的・背景

- 対象モデルの中間状態からトークン候補をまとめて生成し、対象モデルで検証する。作者は単一H200、temperature 0での評価を掲載している。速度向上は評価対象と同時リクエスト数に依存する。

## 収録ファイル

- Safetensors形式で公開。モデルカードによるとパラメータ数はbf16で1.05B、ブロックサイズは16。

## 実行条件

- Qwen/Qwen3.5-9BとDFLASH対応のSGLangまたはvLLMを使用する。カードにはvLLM 0.32.0でのテスト記載がある。SGLangの起動例はtrust-remote-codeを指定するため、実行前に配布コードを確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのUsageに従い、vLLMでは対象をQwen/Qwen3.5-9Bに設定し、speculative-configのmethodをdflash、modelをFSCCS/Qwen3.5-9B-MMFlash、num_speculative_tokensを15に設定する。SGLangの起動例も掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
