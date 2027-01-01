---
name: "jevymarket"
genre: "finance-quant"
url: "https://github.com/markusbug/jevymarket"
repo: "markusbug/jevymarket"
license: "MIT"
flags: ["low-quality", "unverified"]
risk_notes: "measured情報では2026-09-20以降の更新がなく、直近30日・90日のコミットはいずれも0。README記載の情報が現行仕様に合うかは要確認。 README記載のライブ市場での測定値、モデル性能、費用は作者の報告であり、独立検証されていない。実際の損益や再現性も未確認。READMEは2026年9月の費用情報を含むため、現在の料金・API・Polymarket仕様との一致は不明。"
stars: 18
forks: 5
open_issues: 0
size_kb: 99
language: "Python"
created: "2026-09-20"
updated: "2026-09-20"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/thegreatest_sv/status/2126020914869334173"]
fetched_at: "2027-01-01T01:54:32.012220+00:00"
---

# jevymarket

## 出来ること

- READMEによると、Polymarketの市場を条件で絞り、ウェブ検索付きの研究モデルが作る根拠ブリーフを状態に加えてJevへ確率判断を依頼し、設定した条件を満たす場合にGTC指値注文を出すPython製ボット。dry-run、スキャン、調査、判断のみの実行、ポジション表示、統計表示に対応すると記載されている。

## 目的・背景

- READMEでは、Jev単体にはブラウジング機能と最新情報がなく、ニュース依存市場の判断を拒む場合があるため、日付付きの出典入りブリーフを研究モデルで用意してからJevに判断させる設計としている。READMEに記載されたJevの応答時間・費用、およびライブ市場でのanswerable値の変化は作者の報告で、独立測定ではない。

## 依存関係

- README記載: Python 3.12以上、uv、OpenRouter APIキー、Polymarket秘密鍵とウォレット設定。Jevと研究モデルの呼び出しにOpenRouterを使い、Polymarketでのオンチェーン承認手順がある。

## 実行条件

- READMEでは`uv sync`後に`.env`を設定し、`uv run jevymarket run --dry-run`で注文を出さずにパイプラインを実行できるとしている。`run`は既定でライブ発注。実資金を使う前にREADMEのDisclaimerとSecurityを読むよう記載されている。README記載の各サービス仕様や料金が現在も有効かは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/markusbug/jevymarket && cd jevymarket`、`uv sync`、`.env.example`を`.env`へコピーしてOpenRouter APIキー・Polymarket秘密鍵・ウォレットを設定。その後、まず`uv run jevymarket run --dry-run`を実行する。READMEによると、ライブ実行前に`uv run jevymarket setup`でオンチェーン承認を行う。

## 変更履歴

- 2027-01-01: 初回登録
