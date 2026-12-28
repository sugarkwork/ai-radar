---
name: "Hy4.1-flash GGUF"
genre: "model-serving"
url: "https://huggingface.co/Serveurperso/Hy4.1-flash-GGUF"
model: "Serveurperso/Hy4.1-flash-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "KL値・top-token一致率はカード記載の評価コーパスに対する掲載者の測定結果であり、独立した再測定や一般的な利用品質の保証ではない。ライセンス識別子は tencent-hy-license と表示されているが、適用条件の詳細はこのカード上の情報だけでは確定できない。"
downloads: 8228
likes: 4
created: "2026-12-25"
updated: "2026-12-26"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137475399294554187"]
fetched_at: "2026-12-28T16:17:21Z"
---

# Hy4.1-flash GGUF

## 出来ること

- Tencent Hy4.1-flashのGGUF量子化版を配布。モデルカードはテキストと画像に対応すると説明し、llama.cppやvLLMなどの利用例を掲載している。量子化版の品質比較として、BF16に対するKL divergenceとtop-token一致率を文書・チャットの評価コーパスで示す。

## 目的・背景

- モデルカードによると、Q2からQ5のrouted expertsではimportance matrixに加えてgguf-refineで重みの丸めを選び直し、expert出力を元モデルに近づけることを狙っている。Engramテーブルは重み本体と別に扱い、RAMに置く構成とSSDからオンデマンドで読む構成を案内する。

## 収録ファイル

- 複数の量子化GGUF、BF16ディレクトリ、vision projector、importance matrix、tensor typeを記したlayouts、KL評価のコマンドと生ログを含むkld_dataを案内。カードはBF16全体を438.8 GBと記載し、Files表に量子化ごとのサイズ、重みのVRAM/RAM目安、EngramのRAM/SSDサイズ、文書・チャット評価値を掲載している。

## 実行条件

- モデルカードはllama.cpp、vLLM、Docker Model Runner、Ollamaなどの利用例を掲載。llama.cppの例ではEngramをsystem RAMに保持する設定と、lazy modeを有効にしてSSDからオンデマンドで読む設定を案内する。必要メモリは選ぶ量子化と配置によって異なり、動作に必要な最小構成は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、Hugging Face上の量子化GGUFを指定してllama.cppのserverまたはCLIを起動する。手動の例は量子化GGUFとvision projectorを指定し、`-ot per_layer_token_embd=CPU --lazy-mode off -ngl 999 --jinja` を付ける。例示されたファイル名はIQ4_XS_XL。実行例や対応状況は使用するllama.cppの版に依存しうる。

## 変更履歴

- 2026-12-28: 初回登録
