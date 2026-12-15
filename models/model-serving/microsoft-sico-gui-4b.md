---
name: "Sico-GUI-4B"
genre: "model-serving"
url: "https://huggingface.co/microsoft/Sico-GUI-4B"
model: "microsoft/Sico-GUI-4B"
license: "mit"
flags: ["unverified"]
risk_notes: "公式モデルカードによると評価はAndroidWorldのみで、他のアプリや実機での動作はベンチマークされていない。複数ステップの操作では誤りが累積し、画面の誤読や完了誤判定が起こりうる。モデルカード記載の評価値は著者報告で、独立実測ではない。"
downloads: 2807
likes: 85
created: "2026-12-04"
updated: "2026-12-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:21:37.326056+00:00"
---

# Sico-GUI-4B

## 出来ること

- 公式モデルカードは、Sico-GUI-4Bをスクリーンショットと自然言語の指示を入力し、タップ・入力・スクロール・画面遷移などの構造化アクションを出力するAndroid向けマルチモーダルGUIエージェントと説明している。出力座標はスクリーンショットに対し0〜1000に正規化される。

## 目的・背景

- Microsoftは、モデルの操作履歴を次の学習データに反映し、モデルとデータを反復的に改善するData–Model Co-Evolutionの研究として開発したと説明している。Sico-GUI-4BはQwen3.5-4Bを基に調整されたモデル。

## 収録ファイル

- 配布ページでBF16のSafetensorsモデルを確認。公式カードには4Bモデルとして記載されている。

## 実行条件

- 公式Quickstartの条件はPython 3.10以降、bf16の4Bモデルを実行できるGPU、vLLM 0.24.0。結果報告時のTransformersは5.12.1。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式Quickstartでは `pip install "vllm==0.24.0"` の後、`vllm serve microsoft/Sico-GUI-4B --max-model-len 65536 --limit-mm-per-prompt '{"image": 5, "video": 1}' --default-chat-template-kwargs '{"enable_thinking": true}'` でサーバーを起動する。OpenAI互換エンドポイントは `http://localhost:8000/v1`。公式指定のシステムプロンプトテンプレートを使い、タスク、スクリーンショット、履歴を送信する。Android端末やエミュレーター上で一連の操作を実行するには、公式カードが案内するSico-GUI harnessを利用する。これらは公式文書に掲載された手順であり、ここでは動作を独立検証していない。

## 変更履歴

- 2026-12-15: 初回登録
