---
name: "Conductor"
genre: "coding-agent"
url: "https://github.com/capthvnsen/hermes-conductor"
repo: "capthvnsen/hermes-conductor"
license: "MIT"
stars: 33
language: "Python"
created: "2026-11-05"
updated: "2026-11-12"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1556
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と動作例は作者の記述。独立した動作確認はしていない。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121453100183523426"]
fetched_at: "2026-12-13T13:31:23.539239+00:00"
---

# Conductor

## 出来ること

- Hermesを介して複数のコーディングエージェントを起動し、各実行を待機・監視して完了時に通知する。READMEではClaude Code、Codex、Hermes、Grok、Cursor、OpenCodeなどの端末エージェントに対応すると説明されている。各起動・操作はHermesの承認プロンプトを通り、承認回避フラグは追加しない。

## 目的・背景

- 依頼内容を一度伝えると、Hermesが調査や最大5問の確認を経て作業概要を作り、複数エージェントに作業を割り当て、結果を確認する構成を提供する。12エージェントを同時に起動した例はREADME上の作者報告。

## 依存関係

- Hermesが必要。SSH先や組み込み以外のエージェントコマンドを使う場合は、設定でhostsまたはcommandsを明示する。SSHホストを使う実行ではsshとtmuxを使用する。

## 実行条件

- プラグイン導入後に有効化し、Hermesのgatewayとデスクトップアプリを再起動する。メッセージングgateway経由で完了通知を受け取るにはallow_gateway_injectionを有効にする必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `hermes plugins install https://github.com/capthvnsen/hermes-conductor`、続けて `hermes plugins enable conductor` を実行する。gateway経由で使う場合はHermes設定の `plugins.entries.conductor.allow_gateway_injection: true` を設定し、gatewayとデスクトップアプリを再起動する。`/conductor` で到達可能なエージェントを確認し、作業内容と場所を伝える。

## 変更履歴

- 2026-12-13: 初回登録
