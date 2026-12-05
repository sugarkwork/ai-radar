---
name: "cmdk (⌘K)"
genre: "other"
url: "https://github.com/dip/cmdk"
repo: "dip/cmdk"
license: "MIT"
stars: 13191
language: "TypeScript"
created: "2022-07-15"
updated: "2025-10-29"
forks: 384
open_issues: 88
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 798
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/kevindatas/status/2124866592303382910"]
fetched_at: "2026-11-24T09:30:15.089568+00:00"
---

# cmdk (⌘K)

> 出典の確認日時: 2026-11-24 09:29 UTC ～ 2026-11-24 09:30 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Reactのコマンドメニューを作成でき、アクセシブルなコンボボックスとしても使えます。項目のフィルタリングと並べ替え、カスタムフィルター、検索無効化、項目のグループ化や空状態表示に対応します。Radix UIのDialogを組み合わせたダイアログ表示もできます。

## 目的・背景

- READMEでは、コマンドメニューを構成する各要素を組み合わせられるAPIを提供すると説明されています。利用目的や背景の詳しい説明はREADMEにありません。

## 依存関係

- READMEのインストール例は `pnpm install cmdk` です。ダイアログ表示はRadix UIのDialogコンポーネントを組み合わせます。

## 実行条件

- Reactアプリケーションでコンポーネントを描画して利用します。READMEには、対応するReactのバージョンや追加の実行環境条件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pnpm install cmdk` で導入し、`import { Command } from 'cmdk'` で読み込みます。`<Command>` の中に `<Command.Input />` と `<Command.List>`、項目となる `<Command.Item>` を配置します。

## 変更履歴

- 2026-12-05: 初回登録
