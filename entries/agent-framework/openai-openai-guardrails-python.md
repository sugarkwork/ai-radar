---
name: "OpenAI Guardrails: Python"
genre: "agent-framework"
url: "https://github.com/openai/openai-guardrails-python"
flags: ["unverified"]
risk_notes: "READMEからは、機能が対応する自然言語と日本語対応の範囲を確認できません。"
repo: "openai/openai-guardrails-python"
stars: 271
forks: 56
open_issues: 6
size_kb: 5025
language: "Python"
created: "2025-04-09"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 54
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:58:09.164291+00:00"
---

# OpenAI Guardrails: Python

## 出来ること

- OpenAI Python クライアントや OpenAI Agents SDK に組み込むガードレールを提供します。READMEには、キーワード、競合他社名、モデレーション結果、URL、秘密情報、個人情報、参照資料との不一致、 jailbreak、プロンプトインジェクション、NSFWテキスト、トピック範囲外の入力、カスタム指示違反などを検査する機能が挙げられています。また、ラベル付きデータセットを使う評価手順も記載されています。これらはREADMEの機能説明であり、検出精度や実運用上の効果を独立に確認したものではありません。

## 目的・背景

- LLMアプリケーションに設定可能な安全性・コンプライアンスチェックを追加するためのPythonライブラリです。

## 依存関係

- READMEでは、Python 3.11以上が必要とされています。Contains PIIを構成に含める場合は、spaCyの英語モデル en_core_web_sm をビルド時またはデプロイ時に導入する必要があります。評価には `openai-guardrails[benchmark]` の追加依存関係が必要です。Guardrailsは有料のOpenAI APIを呼び出すとREADMEに記載されています。

## 実行条件

- README記載のクイックスタートでは、Guardrailsウィザードで設定ファイル `guardrails_config.json` を作成し、`OPENAI_API_KEY` を設定して `GuardrailsOpenAI` を利用します。Agents SDKとの連携例も掲載されています。API利用料が発生する場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install openai-guardrails` を実行します。
2. Guardrailsウィザードでパイプライン設定を作成し、`guardrails_config.json` として保存します。
3. `OPENAI_API_KEY` を設定します。
4. `from guardrails import GuardrailsOpenAI` でクライアントを読み込み、通常のOpenAIクライアントの代わりに使用します。Contains PIIを設定する場合は、README記載のspaCyモデルも導入します。

## 変更履歴

- 2026-12-04: 初回登録
