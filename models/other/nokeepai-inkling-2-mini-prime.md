---
name: "Inkling-2-Mini-Prime v1.1"
genre: "other"
url: "https://huggingface.co/nokeepai/Inkling-2-Mini-Prime"
model: "nokeepai/Inkling-2-Mini-Prime"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能値は作者が記載した評価結果であり、独立実測ではない。公式カードでは大半の評価が各モデル1回の実行で、小規模セットの1～2ポイント差は偶然の可能性があると説明されている。評価対象は英語のみで、長文書と画像は未測定。日本語対応は確認できない。"
downloads: 1120
likes: 27
created: "2026-11-26"
updated: "2026-12-26"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2126532419583087000"]
fetched_at: "2027-01-02T11:39:55.149932+00:00"
---

# Inkling-2-Mini-Prime v1.1

## 出来ること

- Inkling 2 Mini互換の推論モデル。作者は、追加学習により思考トークンや回答時間を減らし、デバッグ時にコードを書かず説明だけを続ける傾向やループを抑えることを狙ったと説明している。モデルカード記載の比較では、難しいデバッグ課題の解決率は15課題で80%から100%、日常質問の思考トークン中央値は318から137、回答時間は119.9秒から39.9秒。いずれも作者が記載した評価値。

## 目的・背景

- ベースモデルの拒否動作を保ちながら、過剰な思考や停滞を減らす目的で作られたと作者は説明している。Prime v1.1はPrime v1.0のLoRA追加学習をさらに20ステップ継続し、ループしやすいプロンプトでの反復抑制を加えた版。モデルカードは、英語のみを評価し、長文書と画像を未測定としている。

## 収録ファイル

- モデル本体リポジトリにはsafetensors形式の重み、設定、tokenizer、chat template等を収録。手元のllama.cpp、LM Studio、Ollama向けには別のGGUFリポジトリが案内されている。

## 実行条件

- モデルカードはTransformers、SGLang、vLLMでベースモデルと同様に読み込めると案内。作者の実行例ではRTX 5090 32GBを使用。ローカル実行ではGGUFを使い、Q4_K_Mファイルは17.78GBと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ローカル実行例として、GGUFリポジトリからInkling-2-Mini-Prime-v1.1-Q4_K_M.ggufとmmproj-Inkling-2-Mini-Q8_0.ggufを取得し、llama-serverにモデルとmmprojを指定して起動する手順が掲載されている。GPUサーバーではベースInkling 2 Miniの手順に従い、モデル名をnokeepai/Inkling-2-Mini-Primeに差し替える。

## 変更履歴

- 2027-01-02: 初回登録
