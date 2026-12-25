---
name: "jgrep"
genre: "other"
url: "https://github.com/keltokhy/jgrep"
flags: ["unverified"]
risk_notes: "処理時間・費用はREADMEの著者測定値。投稿の「約200ms」は各判定の目安で、994件の処理時間とは区別する。OSの対応範囲は提供READMEに明記されていない。"
repo: "keltokhy/jgrep"
stars: 143
forks: 6
open_issues: 2
size_kb: 419
language: "Python"
created: "2026-09-18"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123408550374355106"]
fetched_at: "2026-12-25T04:14:27.939770+00:00"
---

# jgrep

## 出来ること

- 自然言語で指定した条件に対し、Jevの確率判定を使って一致行を抽出する。逆引き、確率順のランキング、JSONL・CSVの指定フィールド検索、差分や関数単位の判定にも対応。既定では入力順を保持し、`--unordered` で判定完了順に出力できる。

## 目的・背景

- ログや文書、コード差分を意味に基づいて絞り込むためのCLI。READMEではHacker Newsの見出し994件について4.6秒、0.012ドルと報告している。

## 依存関係

- インストール例はuvと`jev-grep`。TypeSafe、OpenRouter、自前ゲートウェイのAPIキー、または別途起動する対応ローカルサーバーを利用する。Go・Cの関数解析にはオプションの`code`依存を追加する。

## 実行条件

- APIキーは環境変数または設定ファイルで指定。実験的なローカル接続は明示指定が必要でキー不要。既定の予算上限は1ドル、行ごとのタイムアウトは15秒。外部API利用時は入力内容が判定先に送信される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv tool install jev-grep` で導入し、`TYPESAFE_API_KEY` を設定する。`jgrep "a complaint about noise" complaints.txt` で一致行を抽出する。送信前の費用見積もりには `--estimate` を使う。

## 変更履歴

- 2026-12-25: 初回登録
