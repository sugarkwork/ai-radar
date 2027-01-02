---
name: "GigaChat 4 37B-A4B"
genre: "agent-framework"
url: "https://huggingface.co/ai-sage/GigaChat4-37B-A4B"
model: "ai-sage/GigaChat4-37B-A4B"
license: "other"
flags: ["unverified"]
risk_notes: "利用条件はNoncommercial License 1.0。モデルカードは37B専用の技術レポートが後日公開予定としており、現時点で参照できる技術レポートは708B向け。対応言語の具体的な一覧と日本語対応は確認できず不明。"
downloads: 4879
likes: 175
created: "2026-11-20"
updated: "2026-12-02"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126443450224808291"]
fetched_at: "2027-01-02T00:56:10.524558+00:00"
---

# GigaChat 4 37B-A4B

## 出来ること

- モデルカードでは、単一のチェックポイントでInstantとReasoningをリクエストごとに選べると説明。ツール呼び出し、構造化出力、コーディング、長文質問応答などの用途を掲げ、SGLangまたはvLLMを使ったOpenAI互換API経由の利用例を掲載している。これらの性能・効果は配布者の説明および評価で、独立検証ではない。

## 目的・背景

- GigaChat 4系列の37Bモデル。MoE、Gated DeltaNet、DeepSeek Sparse Attentionを組み合わせたハイブリッド構成で、最大コンテキスト長は1,048,576トークンとモデルカードに記載。配布者は推論とエージェント用途を想定している。

## 収録ファイル

- このリポジトリは指示調整済みFP8モデル。モデルカードは系列の別配布物としてGGUF版、BF16版、ベースモデル等も案内しているが、それらは本リポジトリの収録物ではない。

## 実行条件

- モデルカードのSGLang例は単一のH100 80GB GPU（TP1）を示し、重みのGPUメモリ使用量を約40GB、追加でキャッシュ等のメモリが必要と説明。SGLangとvLLMの特定コミットを使う手順が記載されている。別の環境での必要メモリや性能はこの記述だけでは確定しない。商用利用はライセンス上の制限対象。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載のSGLangまたはvLLMの手順に沿ってサーバーを起動し、OpenAI互換Chat Completions APIから利用する。推論モードは`chat_template_kwargs.reasoning`を`false`（Instant）または`true`（Reasoning）に設定する。ツール呼び出し例と、Pi・Codex CLI・DeepSeek Harnessの接続設定例も掲載されている。

## 変更履歴

- 2027-01-02: 初回登録
