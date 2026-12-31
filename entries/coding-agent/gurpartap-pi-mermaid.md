---
name: "pi-mermaid"
genre: "coding-agent"
url: "https://github.com/Gurpartap/pi-mermaid"
repo: "Gurpartap/pi-mermaid"
license: "MIT"
stars: 95
language: "TypeScript"
created: "2026-02-05"
updated: "2026-02-23"
forks: 17
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3595
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138530750399955089"]
fetched_at: "2026-12-31T18:50:48.485242+00:00"
---

# pi-mermaid

## 出来ること

- Pi の TUI内にMermaidブロックをASCII図として表示する。幅に応じた描画調整と狭い端末での出力クリップ、Ctrl+Oでソースを展開表示する折りたたみ、パーサーの警告・エラーをLLMコンテキストに追加する機能をREADMEが説明している。大きなブロックには安全制限とキャッシュを使うと記載されている。

## 目的・背景

- Pi の会話内でMermaid図をテキストベースのASCII図として確認し、直近のアシスタントメッセージもコマンドで描画できる拡張。

## 依存関係

- READMEでは Mermaid のパーサーを構文検証に、beautiful-mermaid をASCII描画に使用すると説明している。Pi拡張として動作する。

## 実行条件

- Piへのnpmインストール、またはPi拡張ディレクトリへのGit cloneで導入し、`/reload`またはPiの再起動後に利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install npm:pi-mermaid`で導入し、PiのチャットにMermaidのフェンス付きコードブロックを入力する。直近のアシスタントメッセージを描画するには`/pi-mermaid`を実行する。

## 変更履歴

- 2026-12-31: 初回登録
