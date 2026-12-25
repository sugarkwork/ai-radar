---
name: "Qwen3.8-27B-DFlash2"
genre: "model-serving"
url: "https://huggingface.co/incoai/Qwen3.8-27B-DFlash2"
model: "incoai/Qwen3.8-27B-DFlash2"
license: "apache-2.0"
downloads: 261549
likes: 321
created: "2026-08-18"
updated: "2026-09-17"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133512954184339706"]
fetched_at: "2026-12-25T05:37:12Z"
---

# Qwen3.8-27B-DFlash2

## 出来ること

- Qwen3.8-27B向けの投機的デコード用ドラフトモデル。複数トークンの候補を並列に生成し、対象モデルによる検証に利用する。単独の文章生成モデルではない。

## 目的・背景

- Inco AIはブロック拡散と候補経路の選択による推論高速化を説明している。モデルカードではNVIDIA H200 1枚とSGLangを使った評価を掲載。GSM8K、同時実行数1では通常の自己回帰生成68.9 tok/sに対し236.1 tok/sと報告している。他環境での速度は未確認。

## 収録ファイル

- model.safetensors、config.json、README.md、説明図など。重みはBF16で約19.24億パラメータ。対象モデル本体は別途必要。

## 実行条件

- Qwen/Qwen3.8-27BとDFlash対応の推論サーバーが必要。カードはSGLangのGit版と、指定PRを利用するvLLMの導入例を示す。必要GPUメモリの最低量やOSごとの対応条件はカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick Startに従い、SGLangで対象モデルを指定し、speculative-algorithmをDFLASH、speculative-draft-model-pathをincoai/Qwen3.8-27B-DFlash2、speculative-num-draft-tokensを8に設定する。vLLMの例ではspeculative-configにmethod=dflash、modelに本モデル、num_speculative_tokensに7を指定する。

## 変更履歴

- 2026-12-25: 初回登録
