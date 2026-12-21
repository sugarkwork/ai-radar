---
name: "Open Ontologies"
genre: "rag"
url: "https://github.com/fabio-rovai/open-ontologies"
repo: "fabio-rovai/open-ontologies"
license: "MIT"
stars: 3324
forks: 378
open_issues: 2
size_kb: 240446
language: "Rust"
created: "2026-03-09"
updated: "2026-12-20"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/dpolishuk/status/2134581513261875426"]
fetched_at: "2026-12-21T03:30:43.217185+00:00"
---

# Open Ontologies

## 出来ること

- 公式READMEは、OWL・RDFSの推論と導出証明書、SWRL・RIF Core・Horn-tableルールの評価、SHACL検証、充足可能性の確認、RAG向けの部分グラフ取得、オントロジー変更の計画・影響範囲・適用・監視・ロールバック、各種形式からRDFへのデータ取り込み、MCPサーバーを介したAIアシスタント利用を機能として挙げている。効果や保証の説明はREADMEの主張であり、ここで独立に実測したものではない。

## 目的・背景

- 本番オントロジーの変更を適用前に計画し、影響を確認し、レビュー担当者が検査できる証明を渡すことをREADMEは目的として説明している。Rustの推論エンジンは未検証として扱い、Lean 4のチェッカーで証明証明書を確認する構成を示す。利用者が与えたルールは証明の前提として扱われ、組み込みルールの場合と判定が区別される。

## 依存関係

- READMEには、Rust製で単一バイナリとして配布するとある。証明チェッカーの例ではLean 4とLakeを使用し、「core Lean 4, no Mathlib」と記載されている。その他の依存関係はこのREADME抜粋から確認できない。

## 実行条件

- READMEのチェッカー例は、リポジトリ内の`lean`ディレクトリで`lake build`を実行し、`lake exe oo-horn check`にルール・assertion・結論のTSVファイルを渡す。組み込みルールの有効な証明例、結論を改変した拒否例、利用者ルールを前提として扱う例が載っている。Rust本体や各機能のOS別条件はREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の検査例は、`cd lean && lake build`でチェッカーをビルドしてから、`lake exe oo-horn check ../tests/fixtures/horn/builtin_rules.tsv ../tests/fixtures/horn/asserted.tsv ../tests/fixtures/horn/good.tsv`を実行する。READMEでは有効な証明が`entailed`となる例を示し、結論ファイルのIRIを変更した例は`{"ok":false}`となり終了コード1になると説明している。利用者定義ルールを使うと判定は`entailed_under_supplied_rules`になる例も示されている。

## 変更履歴

- 2026-12-21: 初回登録
