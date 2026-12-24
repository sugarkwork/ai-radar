---
name: "Shift"
genre: "coding-agent"
url: "https://github.com/chen9965/shift"
flags: ["unverified"]
risk_notes: "README記載のSWE-bench Pro V2 HARD-51の48/51件は過去の実行結果で、v0.4.0では再実行されていません。現在の性能を示す実測値としては扱えません。"
repo: "chen9965/shift"
stars: 1418
forks: 203
open_issues: 5
size_kb: 39480
language: "JavaScript"
created: "2026-11-30"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 20
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2136072451918533015"]
fetched_at: "2026-12-24T20:24:06.525186+00:00"
---

# Shift

## 出来ること

- ShiftはClaude Code、Codex、ターミナルまたはローカルワークスペース向けのコーディングエージェント用ハーネスです。Arena Fastは2候補、Arenaは3候補のパッチを比較し、Arenaでは要件から独立にチェックを設計するワーカーも加わります。CLI、MCP、Web、デスクトップの利用方法がREADMEに記載されています。

## 目的・背景

- READMEは、同じ不具合に対する複数の修正案を並行して作り、差分とテスト証拠を比較する構成を説明しています。README中のキャッシュ設定例では、契約上ゼロを維持すべき値について `ttl || 60` と `ttl ?? 60` の違いを独立に作ったテストで区別する例を示しています。例の説明であり、一般的な効果の独立検証ではありません。

## 依存関係

- CLIおよびWebの実行にはNode.js 24以上が必要です。READMEのローカルWebワークスペース手順にはGitも必要と記載されています。モデル呼び出しには接続したプロバイダーのクォータを使います。

## 実行条件

- READMEにはmacOS、Linux、Windowsの対応表示があります。Arenaで編集する場合は、少なくとも1コミットがあり、作業ツリーがクリーンな元のGitリポジトリルートを選びます。候補ごとに別のworktreeを使い、適用前に差分とテスト記録を確認する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 24以上とGitを用意し、対象リポジトリ内でREADME記載の `npx -y https://github.com/chen9965/shift/releases/download/v0.4.0/shift-run-cli-0.4.0.tgz` を実行してローカルWebワークスペースを起動します。CLIからArena Fastを使う場合は、クリーンなGitリポジトリルートで `npx -y https://github.com/chen9965/shift/releases/download/v0.4.0/shift-run-cli-0.4.0.tgz arena "Fix retry backoff edge case" --tier fast` の形式で実行します。

## 変更履歴

- 2026-12-24: 初回登録
