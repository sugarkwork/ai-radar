---
name: "Transcript Coverage Audit"
genre: "eval"
url: "https://github.com/itsdways/transcript-coverage-audit"
repo: "itsdways/transcript-coverage-audit"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-29"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 27
archived: false
flags: ["unverified"]
risk_notes: "The repository README is the available primary source; no independent verification of the tools or upstream export behavior was performed. The README states that no verified provider-specific native export schema was available, and that the audits cannot establish server-history completeness or detect omissions shared by both snapshots."
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:55:16.764987+00:00"
---

# Transcript Coverage Audit

## 出来ること

- Python 3.9以降の `coverage_audit.py` は、手元にある2つの正規化済みマニフェストを比較し、ツール呼び出しと結果の件数・対応関係を調べます。Node.js 20以降または対応ブラウザーの `promise_audit.mjs` は、独立して収集したソース側のイベントと実際のエクスポート側を、同じセッション別名・対象期間・安定したイベントIDで照合します。静的ブラウザーデモも同じ監査コアを使います。どちらも入力は各16 MiBまでで、元の会話内容は受け付けません。

## 目的・背景

- READMEは、Claude Codeの課題報告にある「21件の呼び出し記録に対し結果が13件」という例を、欠落を測る動機として紹介しています。Node版の合成例も既知の欠落結果8件を示しますが、実際に取得した製品の会話記録ではありません。監査結果は提供されたスナップショットと宣言された範囲についての比較であり、サーバー上の履歴が完全であることや、両方に共通する欠落がないことを証明しません。

## 依存関係

- Python監査はPython 3.9以降、イベント監査CLIはNode.js 20以降を実行条件としてREADMEに記載。ブラウザーデモは依存関係のない静的パッケージとして説明されています。

## 実行条件

- リポジトリのREADMEにある例では、Python監査を `python3 coverage_audit.py examples/export.json --reference examples/reference.json`、イベント監査を `node promise_audit.mjs examples/promise-export.json --source examples/promise-source.json` で実行します。単独マニフェストでは内部整合性だけを確認し、イベント監査ではソースの網羅性・エクスポートの包含宣言・同一のセッションと期間などに応じて未確認扱いが残ります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例ファイルを使って上記コマンドを実行します。自分のデータを使う場合は、許可を得て確認できる範囲だけをローカルで指定形式へ正規化し、同じ完了済みセッション期間を比較します。ネイティブエクスポート、JSONL、アーカイブ、隠しセッションフォルダーを直接読み取る機能はありません。

## 変更履歴

- 2027-01-01: 初回登録
