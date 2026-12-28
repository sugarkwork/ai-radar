---
name: "Autoevals"
genre: "eval"
url: "https://github.com/braintrustdata/autoevals"
repo: "braintrustdata/autoevals"
license: "MIT"
stars: 1110
language: "Python"
created: "2023-07-11"
updated: "2026-12-23"
forks: 123
open_issues: 81
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 35
size_kb: 2549
archived: false
flags: ["unverified"]
risk_notes: "READMEは評価手法と利用例を示すが、個々の評価の正確性や品質向上効果を保証するものではない。Braintrust-hosted GatewayはREADMEでベータ期間中無料と記載されているが、確認できる料金・利用条件はこの記述の範囲に限られる。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/kanta13jp1/status/2137423317766168825"]
fetched_at: "2026-12-28T18:14:31.002031+00:00"
---

# Autoevals

## 出来ること

- AIモデルの出力を評価するツール。READMEにはLLM-as-a-judge、ヒューリスティック（Levenshtein距離など）、統計的手法（BLEUなど）が挙げられている。評価カテゴリとして事実性、安全性、RAG評価、埋め込み類似度、JSON妥当性なども列挙されている。

## 目的・背景

- モデル出力を個別の例で評価し、プロンプトを調整したり評価出力をデバッグしたりできるようにする。カスタムプロンプトや出力パース、例外処理を追加できるとREADMEは説明している。評価結果の正確性や実運用上の効果はREADMEだけでは確認できない。

## 依存関係

- PythonではOpenAI Python SDK v0.x/v1.xとの互換性がREADMEに記載されている。既定ではOPENAI_API_KEYを使い、OpenAI互換APIを利用する場合はOPENAI_BASE_URL、Braintrust Gatewayを使う場合はBRAINTRUST_API_KEYなどを設定する例がある。

## 実行条件

- README記載の導入方法はPythonがpip install autoevals、TypeScriptがnpm install autoevals。READMEの要件欄にはPython 3.9以上とある。通常の利用ではAPI認証情報が必要。Braintrust GatewayはREADME上でベータ期間中無料とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは`pip install autoevals`の後、`from autoevals.llm import *`で評価器を読み込み、`Factuality()`を作成する。入力・出力・期待値を渡して評価し、`result.score`や`result.metadata['rationale']`を参照する例がREADMEに掲載されている。TypeScriptにも`Factuality`を呼び出す例がある。

## 変更履歴

- 2026-12-28: 初回登録
