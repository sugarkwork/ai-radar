---
name: "DR-Tulu2-4B"
genre: "rag"
url: "https://huggingface.co/allenai/DR-Tulu2-4B"
model: "allenai/DR-Tulu2-4B"
license: "apache-2.0"
downloads: 7869
likes: 96
created: "2026-11-30"
updated: "2026-12-01"
flags: ["unverified"]
risk_notes: "モデルカードの対応言語は英語。日本語対応は確認できない。ベンチマーク値は著者による報告で、実機での独立検証はしていない。公式カードは研究・教育用途を示し、利用時はAi2 Responsible Use Guidelinesに従うとしている。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:26:42.380313+00:00"
---

# DR-Tulu2-4B

## 出来ること

- 4BパラメータのDeep Researchモデル。公式モデルカードによると、検索とweb terminalなどのツールを利用し、複数ターンにわたり情報を探し、文書を読み、最終回答またはレポートを生成する。モデル単体ではなく、検索環境またはWeb検索APIと適切なツールを組み合わせて使う設計。モデルカードは対応言語を英語としている。

## 目的・背景

- Ai2は、第三者の検索APIへの依存や料金、レート制限を避け、再現可能な学習を行うため、ローカルデータストアを使う模擬検索環境で強化学習したと説明している。General Web、Science、Financeの順に学習。公開されたベンチマーク評価では10件中9件でオープンDeep Researchエージェント中の最高結果と報告されているが、これは作者による評価結果。

## 収録ファイル

- Hugging Faceモデルリポジトリにモデル重み（safetensors、2分割）、設定、tokenizer、chat templateを収録。重みファイルは合計約9.1 GB。

## 実行条件

- 公式モデルカードは、BF16・128Kコンテキストで1セッションを実行する目安として、BF16対応GPUのVRAM 24 GB、システムRAM 32 GB、モデル用空きディスク10 GBを推奨。推論ソフトウェアとローカル検索を使う場合は、コーパスや検索インデックス用の追加容量が必要。Transformers、vLLM、SGLangの利用例を掲載。

対応言語: モデルカード記載の対応言語は英語。（出典: https://huggingface.co/allenai/DR-Tulu2-4B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのvLLM例: `pip install vllm` の後、`vllm serve "allenai/DR-Tulu2-4B"` でサーバーを起動し、OpenAI互換の `/v1/chat/completions` にリクエストを送る。Transformersでは `pipeline("text-generation", model="allenai/DR-Tulu2-4B")` を使う例も掲載。Deep Research用途では検索とweb terminalのツール環境が必要。利用例は公式資料に記載された手順であり、この登録では実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
