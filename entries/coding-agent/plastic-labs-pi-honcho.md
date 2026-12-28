---
name: "pi-honcho"
genre: "coding-agent"
url: "https://github.com/plastic-labs/pi-honcho"
repo: "plastic-labs/pi-honcho"
license: "MIT"
stars: 15
language: "TypeScript"
created: "2026-08-28"
updated: "2026-12-23"
forks: 2
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 602
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2130558279302496634"]
fetched_at: "2026-12-28T21:27:58.346762+00:00"
---

# pi-honcho

## 出来ること

- piの会話をHonchoに保存し、過去の会話やHonchoが導いた結論を検索・参照する機能を追加する。起動時にはメモリ指示とpeer cardをシステムプロンプトに加え、各ターンでプロンプトに関連する情報をHonchoに問い合わせる。

## 目的・背景

- piのセッション、Gitリポジトリ、マシンの短いホスト名をHonchoのスコープに結び付け、会話の文脈を後続のセッションで利用する拡張。READMEではpi 1.0以降が必要とされている。

## 依存関係

- pi 1.0以降とHonchoを利用する。管理サービスへのサインイン、またはセルフホスト環境でのAPIキーが必要。

## 実行条件

- piの拡張として導入する。README記載のnpm導入コマンドは `pi install npm:@honcho-ai/pi-honcho`。導入後、pi内で `/honcho login` を実行してブラウザー、デバイスコード、またはAPIキーでサインインする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@honcho-ai/pi-honcho` を実行する。 2. pi内で `/honcho login` を実行し、利用するサインイン方法を選ぶ。 3. `/honcho` で接続やメモリ件数などの状態を確認する。

## 変更履歴

- 2026-12-28: 初回登録
