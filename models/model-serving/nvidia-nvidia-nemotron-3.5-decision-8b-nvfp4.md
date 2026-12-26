---
name: "NVIDIA Nemotron 3.5 Decision 8B NVFP4"
genre: "model-serving"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4"
model: "nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4"
license: "openmdw-1.1"
downloads: 5891
likes: 587
created: "2026-11-12"
updated: "2026-12-22"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/NVIDIAAI/status/2132869202025607670"]
fetched_at: "2026-12-26T08:18:23.675704+00:00"
---

# NVIDIA Nemotron 3.5 Decision 8B NVFP4

## 出来ること

- 入力されたテキストまたはJSONの証拠と質問に対し、選択肢、真偽の確率、ルーブリックのスコアを構造化JSONで返す意思決定モデル。モデルカードではモデル・ツール選択、文書やチケットの分類・トリアージ、エスカレーション判定などを用途例として挙げている。アプリ側が選択肢や基準を与え、選ばれたツールの実行やしきい値による判断を担う構成。

## 目的・背景

- 大規模モデルや人へ複雑なケースを渡すエージェント構成で、頻繁に発生する範囲の定まった判断を行うためのモデルとしてNVIDIAが説明している。NVFP4版はBF16版を量子化・蒸留した混合精度チェックポイント。モデルカード記載の用途や性能説明は配布者の説明であり、個別用途での性能を保証するものではない。

## 収録ファイル

- Hugging Face上のNVIDIA-Nemotron-3.5-Decision-8B-NVFP4チェックポイント。モデルカードは重みを約7.09 GB（6.60 GiB、推論オーバーヘッド別）と記載。

## 実行条件

- 配布元の例ではLinux、Docker、NVIDIA Container Toolkit、NVIDIA Blackwell GPUを使用し、SGLangまたはNemotronForDecision対応のvLLMでサービングする。PyTorch系の実行環境に対応。モデルカードのSGLang/vLLM例はコンテキスト長とprefill/batch tokenを32,768に設定し、チェックポイントの上限は1 readあたり131,072 tokensだが、実際の上限はサーバー設定とGPUメモリに左右される。精度モードとスループットモードで予測が変わり得るため、用途データで比較するよう記載。

対応言語: 配布元は基盤のMinistralモデルが日本語を含む多数の言語を扱い、意思決定の追加学習には英語と多言語テキストが含まれると説明。対応範囲や品質は言語・タスク別に保証されていない。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4/blob/main/explainability.md）
日本語対応: モデルカードのExplainabilityサブカードは基盤モデルの対応言語に日本語を含め、意思決定の追加学習には英語と多言語テキストが含まれると記載。ただし日本語の個別タスクでの性能保証は記載なし。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4/blob/main/explainability.md）

## 使い方

- モデルカード掲載例ではDockerでSGLangまたはvLLMサーバーを起動し、`/v1/systemone`へJSONリクエストを送る。リクエストに`state`（テキストまたはJSON）と`questions`（質問、型、必要に応じ基準や選択肢）を含め、返答の`answers`から選択結果や確率を読む。モデルカードにはチケット緊急度を真偽確率で判定するSGLang例と、担当チームを選択肢から選ぶvLLM例がある。実行コマンドとパラメータは配布元モデルカードのQuick Start Guideを参照。

## 変更履歴

- 2026-12-26: 初回登録
