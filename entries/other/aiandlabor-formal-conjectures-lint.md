---
name: "formal-conjectures-lint"
genre: "other"
url: "https://github.com/AIandLabor/formal-conjectures-lint"
repo: "AIandLabor/formal-conjectures-lint"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 20
archived: false
flags: ["unverified"]
risk_notes: "READMEはテキスト検査であり、lake build・Leanコンパイラ・CIを置き換えないと説明している。数学的な正しさや引用リンクの有効性も判定しない。投稿の「pre-commitで利用」の具体的な設定例は、提供されたREADME本文の範囲では確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137331629513392504"]
fetched_at: "2026-12-28T02:08:22.678750+00:00"
---

# formal-conjectures-lint

## 出来ること

- Lean 4 ファイルを Formal Conjectures リポジトリの規約に沿ってテキスト検査する。READMEには著作権ヘッダー、category/AMS属性、moduleとpublic section、参照記載、admit・新規axiom、deprecatedなanswer(...)記法などの規則が列挙されている。--strictで警告を失敗扱いにでき、JSONおよびGitHub Actions annotations形式の出力、数字始まりのモジュール名向けlake buildコマンド表示にも対応する。ファイルは読み取り専用で変更しない。

## 目的・背景

- Formal ConjecturesへのPRを出す前に、規約上の問題を素早く見つけるためのテキストレベルの事前検査ツール。READMEのデモでは、規則違反の検出と修正後の警告ゼロを例示している。

## 依存関係

- READMEでは依存パッケージなしと記載。

## 実行条件

- Python 3.9以降。README記載の基本実行例は `python3 fc_lint.py path/to/File.lean`。インストールして `fc-lint` コマンドとして使う方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/AIandLabor/formal-conjectures-lint`、リポジトリへ移動し、`python3 fc_lint.py path/to/File.lean` を実行する。警告も失敗扱いにする場合は `--strict` を付ける。

## 変更履歴

- 2026-12-28: 初回登録
