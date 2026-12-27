---
name: "atopile"
genre: "other"
url: "https://github.com/atopile/atopile"
repo: "atopile/atopile"
license: "MIT"
stars: 4304
language: "Python"
created: "2023-12-19"
updated: "2026-10-14"
forks: 284
open_issues: 34
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 163211
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2131733909457276936"]
fetched_at: "2026-12-27T09:39:46.642420+00:00"
---

# atopile

## 出来ること

- `.ato`ファイルで電子回路のモジュールやインターフェースを宣言的に記述する。コンパイラーが制約を解き、部品を選び、チェックを実行してKiCadレイアウトを更新する。BOM、製造・組立データ、レポートもビルド出力として挙げられている。

## 目的・背景

- 回路設計の再利用可能なモジュール化、設計意図を式で記述すること、離散部品のパラメトリック選定を目的としてREADMEで紹介されている。

## 依存関係

- VS CodeまたはCursor拡張機能を使う導入方法が案内されている。KiCadはレイアウトを開く場合に推奨されるが、開始時には必須ではない。

## 実行条件

- 対応OSはmacOS、Linux、Windows（WSL推奨）。推奨エディターはVS CodeまたはCursor。KiCadはレイアウト用に推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 拡張機能をインストールし、エディターで「atopile: Open Example」を実行して例を選択する。atoメニューバーの再生ボタンを押すか、ターミナルで`ato build`を実行してビルドし、準備ができたらレイアウトを開く。

## 変更履歴

- 2026-12-27: 初回登録
