---
name: "DSPy"
genre: "agent-framework"
url: "https://github.com/stanfordnlp/dspy"
repo: "stanfordnlp/dspy"
license: "MIT"
stars: 39662
language: "Python"
created: "2023-01-09"
updated: "2026-12-25"
forks: 3655
open_issues: 1006
commits_30d: 92
commit_cadence: "daily"
commits_90d: 100
size_kb: 191360
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136568163445952867"]
fetched_at: "2026-12-25T22:35:10.852407+00:00"
---

# DSPy

## 出来ること

- Pythonコードで言語モデルを使うモジュール型AIシステムを構築し、プロンプトや重みを最適化する。READMEは分類器、RAGパイプライン、エージェントループを用途例として挙げている。

## 目的・背景

- 壊れやすいプロンプトを個別に組む代わりに、合成可能なPythonコードで言語モデルの処理を記述し、LMに高品質な出力をさせるためのフレームワークとして説明されている。品質向上の効果はREADMEの説明であり、独立実測ではない。

## 依存関係

- READMEによると、現在のLM連携は同梱のネイティブ lm15 エンジンを使い、LiteLLMの実行時依存やフォールバックはない。プロバイダー設定、カスタムLM、テキスト補完、埋め込みの変更点はLM移行ガイドを参照するよう案内されている。

## 実行条件

- Python環境で `pip install dspy` によりインストールする手順がREADMEにある。最新のmainから入れる場合は `pip install git+https://github.com/stanfordnlp/dspy.git`。OS別条件や対応Python版は添付READMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python環境で `pip install dspy` を実行してインストールする。READMEは詳しい使い方について公式ドキュメント https://dspy.ai/ を案内している。

## 変更履歴

- 2026-12-25: 初回登録
