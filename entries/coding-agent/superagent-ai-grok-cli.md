---
name: "grok-cli"
genre: "coding-agent"
url: "https://github.com/superagent-ai/grok-cli"
flags: ["unverified"]
risk_notes: "xAI公式製品ではない。投稿の「Grok Botが独自のクラウドコンピューターを持つ」という説明はREADMEでは確認できない。デスクトップ操作はmacOS上の端末にアクセシビリティ権限を付与する方式と説明されている。API利用料金は添付READMEでは不明。"
repo: "superagent-ai/grok-cli"
stars: 3531
forks: 427
open_issues: 36
size_kb: 1311
language: "TypeScript"
created: "2025-07-14"
updated: "2026-07-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2136012912732860539"]
fetched_at: "2026-12-25T02:22:57.227540+00:00"
---

# grok-cli

## 出来ること

- READMEによると、Grok APIに接続してコード編集やテスト実行を依頼できるターミナルエージェント。X・Web検索、サブエージェントへの委任、画像・動画生成、セッション再開、JSON形式の出力に対応する。macOSではcomputerサブエージェントによるホストのデスクトップ操作を説明している。

## 目的・背景

- 対話型の開発作業やCIなどの非対話処理にGrok APIを利用するためのコミュニティ製ツール。xAIとの提携・承認・後援はない。

## 依存関係

- 代替インストール方法ではBunが必要。対話UIはOpenTUIを使用し、macOSのデスクトップ操作にはagent-desktopを使用する。

## 実行条件

- Grok APIキーが必要。対話UIには対応するターミナルを推奨。macOSでデスクトップ操作を使う場合はターミナルにアクセシビリティ権限が必要。--promptによる非対話実行はターミナルUIに依存しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Grok APIキーを用意し、README記載のBun経由の方法で `bun add -g grok-dev` を実行する。`grok` で対話モードを開始する。非対話処理には `grok --prompt "run the test suite and summarize failures"` を使う。

## 変更履歴

- 2026-12-25: 初回登録
