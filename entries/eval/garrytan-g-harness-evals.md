---
name: "g-harness-evals"
genre: "eval"
url: "https://github.com/garrytan/g-harness-evals"
repo: "garrytan/g-harness-evals"
license: "MIT"
stars: 198
language: "Python"
created: "2026-11-05"
updated: "2026-12-18"
forks: 13
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 907967
archived: false
flags: ["unverified"]
risk_notes: "添付READMEの範囲では、投稿にあるClaude Code 2.1.322での52課題、Fable 5.2の82.7%、Opus 5.5の84.6%、解けた1問あたりの費用比2.80倍を確認できない。これらの比較条件と数値は投稿者の記述であり、独立確認されていない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/tetumemo/status/2121898517069529596"]
fetched_at: "2026-12-18T10:28:40.722404+00:00"
---

# g-harness-evals

## 出来ること

- モデルとタスクを固定したときに、エージェントの指示、ツール、メモリ、アクセス規則、スケジューリングなどのハーネス要素が、解決率・信頼性・安全性・成功あたりの時間と費用にどう影響するかを評価する。READMEには研究ノート、ベンチマーク報告、ランキングへの導線がある。

## 目的・背景

- モデル評価の結果はハーネスの構成要素を変えると変化しうるため、モデル効果とハーネス効果を分けて調べることを目的としている。README記載の各研究結果は当該評価の条件下の報告であり、他の課題や利用条件での効果を保証しない。

## 依存関係

- READMEのオフライン検証手順はGit、Bun 1.4.3以上、Python 3を挙げ、依存関係のインストールにbun install --frozen-lockfileを使う。

## 実行条件

- README記載の検証手順では、依存関係を一度インストールした後、APIキーなしでオフライン実行できる。これは公開済みの分析結果とコミット済みの試行・較正記録との照合であり、推論の再実行や採点器の独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: git clone https://github.com/garrytan/g-harness-evals.git、cd g-harness-evals、bun install --frozen-lockfile、bun run verify --run 2026-12-simplify-278121。期待出力はMATCH、公開ファイル2件の再構築、1,047個の数値比較、終了コード0。READMEは、この検証が推論を再実行せず、採点器も独立検証しないと説明している。

## 変更履歴

- 2026-12-18: 初回登録
