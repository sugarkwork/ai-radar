---
name: "Qwen3.5-4B-MMFlash"
genre: "model-serving"
url: "https://huggingface.co/FSCCS/Qwen3.5-4B-MMFlash"
model: "FSCCS/Qwen3.5-4B-MMFlash"
license: "apache-2.0"
downloads: 216
likes: 2
created: "2026-11-08"
updated: "2026-11-17"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:11:33Z"
---

# Qwen3.5-4B-MMFlash

## 出来ること

- Qwen/Qwen3.5-4Bの画像・テキスト入力向け投機的デコード用ドラフト。対象モデルの隠れ状態から16トークンの候補をまとめて生成し、対象モデルが検証する。単独の文章生成モデルとしては使用しない。

## 目的・背景

- 画像に依存するトークンの学習損失を重み付けし、DFlashのドラフト構造を利用する。作者は推論高速化を報告しているが、速度はGPU、入力、同時実行数などの条件に依存する。

## 収録ファイル

- 配布先のmainにはmodel.safetensors、config.json、README.md、.gitattributes、assetsがある。カード記載のドラフトは537Mパラメータ、BF16。

## 実行条件

- 対象モデルQwen/Qwen3.5-4Bと組み合わせる。作者のREADMEはSGLang 0.5.23およびvLLM 0.33.0での確認を記載。Linux向けシェル形式の例がある。Windows対応と最低GPUメモリは確認できない。モデルカードのライセンス表記はApache-2.0。コードリポジトリのMIT表記とは対象が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のREADMEのSGLang例では、sglang==0.5.23を用意し、SGLANG_ENABLE_OVERLAP_PLAN_STREAM=1を設定してpython -m sglang.launch_serverを起動する。--model-path Qwen/Qwen3.5-4B、--speculative-algorithm DFLASH、--speculative-draft-model-path FSCCS/Qwen3.5-4B-MMFlash、--speculative-dflash-block-size 16を指定する。注意書きにあるattention設定などは公式READMEのQuick Startを参照。vLLMではspeculative-configのmethodをdflash、modelを本ドラフト、num_speculative_tokensを15に指定する。

## 変更履歴

- 2026-12-22: 初回登録
