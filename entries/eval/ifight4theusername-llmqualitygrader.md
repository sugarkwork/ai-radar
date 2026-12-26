---
name: "LLM Quality Grader"
genre: "eval"
url: "https://github.com/ifight4theusername/llmQualityGrader"
repo: "ifight4theusername/llmQualityGrader"
license: "GPL-3.0"
stars: 14
language: "Python"
created: "2026-12-20"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 47029
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるMuse Glimmer 1.5の96.7点やモデル間の差は、添付READMEから確認できない。記載されたランキングや数値は独立に確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136658863407477180"]
fetched_at: "2026-12-26T22:19:18.929078+00:00"
---

# LLM Quality Grader

## 出来ること

- 実用的な技術・業務分野の92問を使い、ローカルLLMの回答を機械的に採点する。core、hard、ultraの3段階を選べ、全体・段階別・カテゴリ別のスコアを出力する。コード作成問題ではサンドボックス内で隠しテストを実行する。

## 目的・背景

- 人手やLLM採点者に頼らず、モデル構成を同じ問題セットで比較できる評価ツールとしてREADMEに説明されている。比較時は同一の質問セットを使うようREADMEが案内している。

## 依存関係

- READMEには個別のPythonパッケージ依存一覧の記載なし。コード作成問題の隠しテストではTypeScript、Python、SQLite、C++を扱うと記載されている。

## 実行条件

- Python 3で `python3 run.py` を実行する手順が示されている。モデルサーバーのURLまたはホストとポートを指定して実行する。APIキーはサーバーが要求する場合に指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `python3 run.py` を起動し、サーバーURL/ホスト、ポート、推論レベル、問題セット、実行回数、並列数、最大トークン数などを入力する。非対話実行では `python3 run.py run --url <server> --port 8000 --effort high --tier all --runs 3` の形式がREADMEに記載されている。

## 変更履歴

- 2026-12-26: 初回登録
