---
name: "Qwen3.5-4B-3D-Coder"
genre: "coding-agent"
url: "https://huggingface.co/ccore/Qwen3.5-4B-3D-Coder"
model: "ccore/Qwen3.5-4B-3D-Coder"
license: "apache-2.0"
downloads: 613685
likes: 1071
created: "2026-10-25"
updated: "2026-11-06"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2123268820039045453"]
fetched_at: "2026-12-24T18:33:08Z"
---

# Qwen3.5-4B-3D-Coder

## 出来ること

- Three.jsを使ったインタラクティブな3Dシーンを含むコード生成向けのモデル。公式モデルカードには、建築・庭園・ボクセル環境・家具などの生成例が掲載されている。画像入力を使ったシーン生成は、Q4_K_MまたはQ8_0のGGUFとQwen3.5-4Bのvision encoder/projectorを組み合わせる方法が案内されている。

## 目的・背景

- CCOREによるQwen/Qwen3.5-4Bベースの独立ファインチューン。モデルカードでは、小規模言語モデルによる汎用コーディングと3Dシーン生成の可能性を探る開発中のプレビューと説明されている。

## 収録ファイル

- 公式リポジトリにはSafetensors形式のFP16重みとQ4_K_M・Q8_0のGGUF版がある。FP16版には重みの4シャード、モデル設定、tokenizer、generation configuration、chat template、image/video processor settingsが含まれる。学習データセットは別のHugging Faceページで公開され、公式モデルカードによると4,146例（学習3,933例、検証213例）を収録。データセットのライセンスはMIT。

## 実行条件

- モデルカードは、FP16重みをTransformers 5.20.2でロードしてテキスト生成したと記載。GGUFの画像入力例ではllama.cpp b11889、モデルファイル、vision projector、64K contextなどの設定を案内し、projector分の追加メモリと画像トークンによるコンテキスト消費に言及している。LM StudioではMTPを無効にするよう記載。必要なメモリ量や環境ごとの性能はモデルカードから一律には確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- GGUF版の基本生成設定として、temperature 0.6–0.8、top-p 0.90–0.95、repeat penalty 1.0、top-k 20–40をモデルカードが提示。画像入力では、対応するGGUFとvision projectorをllama.cppで読み込み、WebUIから画像とプロンプトを送る手順がある。

## 変更履歴

- 2026-12-24: 初回登録
