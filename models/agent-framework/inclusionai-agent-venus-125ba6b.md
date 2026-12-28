---
name: "Agent-Venus-125BA6B"
genre: "agent-framework"
url: "https://huggingface.co/inclusionAI/Agent-Venus-125BA6B"
model: "inclusionAI/Agent-Venus-125BA6B"
license: "other"
downloads: 3566
likes: 162
created: "2026-12-22"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "能力・安全性・効率のベンチマーク値は配布者掲載の結果であり、独立検証は未確認。公式例はBF16・4 GPU・256Kコンテキスト設定を示すが、別環境での必要メモリや実用性能は未確認。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/kusurichan_/status/2137168110495142128"]
fetched_at: "2026-12-28T01:03:55.310473+00:00"
---

# Agent-Venus-125BA6B

## 出来ること

- 公式モデルカードでは、ツール利用、ファイル操作、ブラウザー操作、デスクトップアプリ操作を想定したマルチモーダルMoEエージェントと説明されている。画像とテキストを入力するTransformers例、およびツール呼び出し・CUA向けの設定例も掲載。能力や安全性の数値は配布者が示したベンチマーク結果であり、独立した再現確認とは区別する。

## 目的・背景

- 配布者は、長い作業を実行するエージェントの能力と安全性の両立を目的として説明している。モデルカード掲載の比較ではAgent-Venus-125BA6BをQwen3.8-Flash-Nextベース、総パラメータ125B・アクティブ6Bとしている。

## 収録ファイル

- Hugging Face配布ページにSafetensors形式の重み、README.md、README_CN.md、LICENSE、chat_template.jinja、config.json等が掲載されている。ページ表示のモデルサイズは180B params、Tensor typeはBF16・I64。

## 実行条件

- 公式のQuick StartはvLLM、4 GPU、BF16重み、256Kコンテキストの設定例を掲載し、並列度とコンテキスト長はハードウェアに合わせて調整するよう案内している。vLLMのほかSGLang、Transformersの利用例もある。実際の必要メモリや他構成での動作はここでは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では `pip install vllm` の後に `vllm serve inclusionAI/Agent-Venus-125BA6B` でサーバーを起動し、OpenAI互換の `/v1/chat/completions` を利用する。CUAでは公式説明に従い、指定のvLLM parserを保ち、Agent-Venusのツール定義をリクエストごとに渡す。ライセンスはQwen Community License 1.0で、100,000,000超の月間アクティブユーザーまたは月間売上US$20,000,000超の商用製品・サービスにおけるモデル名表示条件、およびModel as a Service／AI Work Assistantの商用利用に関する別ライセンス条件が記載されている。

## 変更履歴

- 2026-12-28: 初回登録
