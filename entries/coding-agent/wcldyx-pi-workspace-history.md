---
name: "pi-workspace-history"
genre: "coding-agent"
url: "https://github.com/wcldyx/pi-workspace-history"
repo: "wcldyx/pi-workspace-history"
license: "MIT"
stars: 35
language: "TypeScript"
created: "2026-04-28"
updated: "2026-12-19"
forks: 7
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 17
size_kb: 12228
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値は作者による測定結果で、独立した実測ではありません。復元対象外のパスや、履歴に保存されない変更の制約を確認してください。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138168389990334577"]
fetched_at: "2026-12-31T12:31:52.310862+00:00"
---

# pi-workspace-history

## 出来ること

- Piのプロンプト単位でワークスペースのファイル状態と会話位置を記録し、`/undo`で直前の操作前へ戻せます。`/redo`で戻した操作を再適用し、`/tree`または二重Escapeで会話内の位置を選び、対応するファイル状態も復元できます。`/diff [n]`は変更差分の表示、`/checkpoint [label]`は現在のファイル状態の保存、`/history-status`は履歴の状態や保存場所、スキップされたファイル、直近のエラーの表示に使います。

## 目的・背景

- READMEでは、Piのエージェント操作でファイルが変更された場合に、ファイルと会話をまとめて以前の状態へ戻せる拡張として説明されています。履歴はプロジェクト外のセッション別Gitリポジトリに保存され、プロジェクト自体がGitリポジトリでなくても利用できます。

## 依存関係

- README記載の要件はPi 0.84.4以降、Node.js 22.19.0以降、PATH上の`git`です。

## 実行条件

- Piをプロジェクトディレクトリで起動します。既定の自動有効化には、`.git`、`.jj`、`package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml`などのプロジェクトマーカーが必要です。プロジェクトの`.pi/settings.json`または`~/.pi/agent/settings.json`で設定できます。Pi 1.xではプロジェクト設定の適用にフォルダーの信頼が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 全プロジェクトにインストールする場合は`pi install npm:pi-workspace-history`、現在のプロジェクトだけなら`pi install -l npm:pi-workspace-history`を実行します。単発で試す場合は`pi -e npm:pi-workspace-history`を使い、プロジェクトディレクトリでPiを起動して`/undo`を入力します。

## 変更履歴

- 2026-12-31: 初回登録
