---
name: "Inkling-2-Mini (UD-Q4_K_XL) for AMD Loom"
genre: "model-serving"
url: "https://huggingface.co/loom-fun/unsloth-Inkling-2-Mini-loom"
model: "loom-fun/unsloth-Inkling-2-Mini-loom"
license: "apache-2.0"
downloads: 2967
likes: 37
created: "2026-11-21"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "性能値は配布者がAMD Ryzen AI Max+ 395／Radeon 8060S、Ubuntu 24.04上で測定した報告です。別環境での性能は確認されていません。正確性ゲートは、kernel_testsとlogitsに証拠がなく、他の掲載ゲートもこのパッケージでは未再実行（前ビルドでの結果のみ）と記載されています。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124323508859572285"]
fetched_at: "2026-12-26T18:44:04+00:00"
---

# Inkling-2-Mini (UD-Q4_K_XL) for AMD Loom

## 出来ること

- 配布ページの説明では、非変更のInkling-2-Mini GGUFチェックポイント向けに生成したLoomプログラムとmodel.jsonを含むパッケージ。OpenAI形式のチャット補完API、tool calling、思考出力の設定、投機的デコード、画像入力に対応すると記載されています。パッケージの設定値は1リクエストあたり262,144トークン、最大出力65,536トークン、同時4リクエストです。

## 目的・背景

- 配布者はAMD Ryzen AI Max+ 395（Strix Halo）上で生成したパッケージと説明しています。性能表は同一マシン・同一ジョブでのLoomとllama.cpp比較として掲載され、値は3セッションの中央値とされています。これは配布者の測定報告です。

## 収録ファイル

- 配布ページには `program/*.loom`、`weights.loom`、`model.json`／`model.json.lock`、`tokenizer.json`、`llm_config.json`、`info.json`、測定ログ、再現用スクリプトが記載されています。参照チェックポイントは `unsloth/Inkling-2-Mini-GGUF` の `Inkling-2-Mini-UD-Q4_K_XL.gguf`。

## 実行条件

- Quick startでは `hrx-loom[hf]==0.3.0` をpipxで導入し、`loom-fetch`でパッケージを取得してAMD GPU用device設定で `loom-serve` を起動します。測定環境はAMD Ryzen AI Max+ 395／Radeon 8060S、Ubuntu 24.04。ページはRadeon AI PRO R9700を対象外・未測定と明記しています。既定コンテキストは262,144トークンで、512kと1Mの設定は現時点で未対応と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ記載の手順は、`pipx install "hrx-loom[hf]==0.3.0"`、`loom-fetch huggingface:loom-fun/unsloth-Inkling-2-Mini-loom:chat --materialize=copy --output=Inkling-2-Mini`、`loom-serve --model=Inkling-2-Mini '--device=amdgpu://?completion_spin_ns=4294967295' --pool_backing=elastic --memory_prewarm_bytes=8gib` の順です。起動後は `http://127.0.0.1:8080/v1/chat/completions` にJSONをPOSTする例が掲載されています。

## 変更履歴

- 2026-12-26: 初回登録
