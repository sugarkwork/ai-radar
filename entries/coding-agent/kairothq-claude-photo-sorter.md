---
name: "Claude photo sorter"
genre: "coding-agent"
url: "https://github.com/kairothq/claude-photo-sorter"
repo: "kairothq/claude-photo-sorter"
license: "MIT"
stars: 656
language: "Python"
created: "2026-11-03"
updated: "2026-11-14"
forks: 134
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 15221
archived: false
flags: ["unverified"]
risk_notes: "1,000枚あたり約4分という速度はREADMEの記載で、独立した実測値ではありません。Jev利用時の料金は「ファイルごとに課金、約980トークン」とされますが、具体的な単価はREADMEにありません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Ryrenz/status/2123719251508822250"]
fetched_at: "2026-12-25T18:17:03.253902+00:00"
---

# Claude photo sorter

## 出来ること

- 写真・動画をフォルダーに分類し、同一コピー、連写、再保存されたスクリーンショットを`_Review`へ整理します。スクリーンショットはピクセル比較も行うとREADMEに記載されています。分類結果の閲覧・移動ができるローカルダッシュボードと、`sorted.csv`・`duplicates.csv`を出力します。

## 目的・背景

- カメラロールなどに混在した写真・動画の整理を支援するツールです。READMEによると、元ファイルを読み取り、分類済みコピーを作成します。

## 依存関係

- セットアップ時にPythonパッケージを`.venv/`へ導入します。動画プレビューにはffmpegが必要です。Claude分類はClaude Codeをバックグラウンドで実行し、任意のJev分類はAPIキーを`.env`に設定して利用します。

## 実行条件

- Python 3.9以降が必要です。READMEはMacを案内しつつWindowsとLinuxも動作すると記載しています。Claude分類にはClaudeプランとClaude Codeが必要で、READMEの説明ではAPIキーは不要です。Jevは任意で、ファイルごとの課金とAPIキーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeをインストールしてターミナルで起動し、Claudeに`Set up and open https://github.com/kairothq/claude-photo-sorter`と入力します。ダッシュボードで入力フォルダーとコピー先を選び、`Start sorting`を押します。READMEは1,000枚あたり約4分と案内しています。

## 変更履歴

- 2026-12-25: 初回登録
