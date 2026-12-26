---
name: "Jevvy"
genre: "coding-agent"
url: "https://github.com/PanAchy/jevvy"
repo: "PanAchy/jevvy"
license: "MIT"
stars: 36
language: "TypeScript"
created: "2026-09-18"
updated: "2026-12-24"
forks: 3
open_issues: 0
commits_30d: 62
commit_cadence: "daily"
commits_90d: 96
size_kb: 7461
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2132468391872958507"]
fetched_at: "2026-12-26T17:10:07.950901+00:00"
---

# Jevvy

## 出来ること

- コーディングエージェントのシェル権限リクエストを判定し、すべてのチェックを通ったコマンドを一度だけ承認します。不確かな場合やチェックを通らない場合は、通常のエージェントの権限確認フローに戻します。READMEではOpenCodeとClaude Codeへの対応を案内しています。

## 目的・背景

- エージェントの権限フローに判定モデルを組み込み、無害と判定されたシェルコマンドの承認を自動化するプラグイン集です。

## 依存関係

- Node.js 22.19以降が必要です。OpenCode 2.3.0以降、Claude Code、またはその両方に対応するとREADMEにあります。Claude Codeのみの利用にはOpenCodeは不要です。

## 実行条件

- README記載の導入方法は `npx @jevvy/permissions init` です。初期設定でプロバイダーを選択し、利用するエージェント環境にJevvyを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.19以降の環境で `npx @jevvy/permissions init` を実行し、プロバイダーと利用するエージェント環境を設定します。削除時は `npx @jevvy/permissions remove` を実行します。設定やレビュー履歴の削除前には確認があるとREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
