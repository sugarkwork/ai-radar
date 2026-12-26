---
name: "pi-cc-extensions"
genre: "coding-agent"
url: "https://github.com/minuque/pi-cc-extensions"
repo: "minuque/pi-cc-extensions"
stars: 166
forks: 42
open_issues: 2
size_kb: 17228
language: "TypeScript"
created: "2026-07-20"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2124397500186374306"]
fetched_at: "2026-12-26T22:40:45.382490+00:00"
---

# pi-cc-extensions

## 出来ること

- Piのツール出力をClaude Code風に表示し、ツール要約の折り畳みやedit/writeのdiff表示を行う。`/context`でコンテキストやSystem promptなどを確認でき、`Ctrl+O`で会話履歴を閲覧、`@`で過去のSessionやSubAgentの有効なコンテキストを参照できる。状態欄にはモデル、コンテキスト、キャッシュ、費用、token、git情報などを表示でき、4種類のテーマが付属する。詳細な設定項目はREADMEに掲載されている。

## 目的・背景

- PiのTUIをClaude Code風にし、作者の好みと実用機能を追加する拡張。READMEは「无额外内置工具」（追加の内蔵ツールなし）と説明している。

## 依存関係

- README記載の互換条件はNode.js `>=22.19.0`、Pi `^1.5.1`。

## 実行条件

- Piから`pi install npm:pi-cc-extensions`または`pi install git:github.com/minuque/pi-cc-extensions`で導入し、インストール後に`/reload`を実行する手順がREADMEにある。ローカル開発用の`./test.sh`はmacOS/LinuxでNode.jsとPiが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piのコマンドラインで`pi install npm:pi-cc-extensions`を実行し、導入後に`/reload`。設定は`~/.pi/agent/pi-cc-extensions.json`で行い、`/ccstyle`から表示・機能設定を開ける。

## 変更履歴

- 2026-12-26: 初回登録
