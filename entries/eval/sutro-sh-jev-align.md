---
name: "jev-align"
genre: "eval"
url: "https://github.com/sutro-sh/jev-align"
repo: "sutro-sh/jev-align"
license: "Apache-2.0"
stars: 323
language: "Python"
created: "2026-09-19"
updated: "2026-11-04"
forks: 26
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 15
size_kb: 5741
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は独立検証していない。実用性と再現性は未確認。公開レジストリへの公開ではラベル付きデータも含まれるため、共有可能なデータか確認が必要。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122683876573102485"]
fetched_at: "2026-12-23T02:13:21.607235+00:00"
---

# jev-align

## 出来ること

- READMEによると、jev-align はデータセットを評価し、不確実性の高い行とランダムな監査用サンプルを選んでラベル付けを促す。蓄積したラベルや任意の理由を使い、GEPAで関数定義の改善案を作成する。スコア、不確実性の変化、定義の差分を表示し、利用者は提案を承認・却下・巻き戻し・再開できる。Binary、Multiclass、Multilabel、Score のタスクに対応するとREADMEに記載されている。

## 目的・背景

- 判断モデルを使う AI Function を作成・改善する実験的 CLI としてSutroが説明している。READMEでは、本番利用時の例を収集し、後からラベル付けして次の改善案につなげる運用も案内されている。これらの機能説明と効果はREADMEの記載であり、独立した実機検証結果ではない。

## 依存関係

- READMEでは Python 3.11 以降を要求し、`uv tool install jev-align` または `pip install jev-align` による導入を案内している。利用する判断モデルのバックエンドに応じて、TypeSafe、OpenAI、Anthropic、Gemini等の認証情報を環境変数に設定する。GEPAのreflection modelは判断モデルとは別に設定する。

## 実行条件

- README記載の基本手順は、Python 3.11以降の環境で `uv tool install jev-align` を実行し、利用するバックエンドのAPIキー等を環境変数に設定して `jeva` を起動すること。CSVを最適化する例は `jeva optimize posts.csv --question "Is the post related to aviation?" --column title --column text --pool-size 1000`。標準ではデータの先頭1,000行（それ未満なら全行）を使うとREADMEにある。バックエンドごとの必要認証情報はREADMEのModel backends表を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、`uv tool install jev-align` を実行し、例として `TYPESAFE_API_KEY` と `OPENAI_API_KEY` を環境変数に設定して `jeva` を起動する。別バックエンドを使う場合はREADMEのModel backends表にある認証情報と `--backend` / `--backend-model` を指定する。

## 変更履歴

- 2026-12-23: 初回登録
