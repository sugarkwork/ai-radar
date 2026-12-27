---
name: "Parsimony"
genre: "eval"
url: "https://github.com/La5u/Parsimony"
repo: "La5u/Parsimony"
stars: 14
forks: 3
open_issues: 0
size_kb: 82617
language: "Python"
created: "2026-09-21"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 41
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131857636232417445"]
fetched_at: "2026-12-27T08:02:13.817404+00:00"
---

# Parsimony

## 出来ること

- AIエージェントが課題を解く際に追加・削除したコード量を構文単位で数え、純増分を比較する。コメント、整形、テスト、ドキュメント、生成ファイルは計数対象外。README記載の比較サイトでは、モデルやエージェント構成別の結果を閲覧できる。

## 目的・背景

- 課題の解決率と、解決に伴って追加されたコード量をあわせて比較するための計測ツール。人間による修正がある場合は同じ課題での人間の変更量と比較し、ない場合は他モデルとの比較を行う。

## 依存関係

- READMEでは、基本実行にPython 3.12以上を要求。JavaScript・TypeScriptの利用には `npm ci`、Goの利用にはCコンパイラと `pip install '.[languages]'` が案内されている。

## 実行条件

- READMEの例では、SWE-benchデータセットを用意し、`python -m parsimony dataset` と `python -m parsimony analyze` を実行してパッチを計測する。サイト全体の再構築には `scripts/rebuild-site.sh` を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に従い、リポジトリを浅くcloneして `cd Parsimony`、`scripts/check.sh` を実行する。計測例は `python -m parsimony dataset --output verified.jsonl` でデータセットを作成し、続けて `python -m parsimony analyze 20250522_sweagent_claude-4-sonnet-20250514 --dataset verified.jsonl --limit 5 --output results.jsonl` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
