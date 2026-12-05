---
name: "model-effort-router"
genre: "coding-agent"
url: "https://github.com/cmdaltctr/model-effort-router"
repo: "cmdaltctr/model-effort-router"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-11-18"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 107
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能と設定手順を説明していますが、実機での動作や効果は独立に確認していません。TypeSafe APIキーなしで使う組み込み分類器はeffortを上げるだけで、下げないとREADMEに記載されています。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/GitTrend0x/status/2125220584623640879"]
fetched_at: "2026-11-25T17:28:11.522640+00:00"
---

# model-effort-router

> 出典の確認日時: 2026-11-25 17:27 UTC ～ 2026-11-25 17:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeの各タスクのプロンプトを分類し、メイン会話のreasoning effortと、開始時のサブエージェントのmodel・effortを設定するmodです。任意で安価なモデルへの委任を促すヒントも出します。リクエストごとのmodelとeffortはフッターで確認できます。

## 目的・背景

- READMEによると、メイン会話のmodel変更はデフォルトでは行いません。プロンプトキャッシュが無効になるためです。サブエージェントは空のコンテキストで始まるため、model選択でキャッシュを失わないと説明されています。

## 依存関係

- Claude Codeのプラグインとして動作します。タスク判定にはTypeSafe System OneのJev、Vercel AI Gateway、またはClaude Code内蔵分類器を使用できます。TypeSafe APIキーとVercel AI Gatewayキーは任意です。

## 実行条件

- README記載のワンステップインストール要件はClaude Code 2.1.292以降です。Claude Code 2.1.287以降は追加設定なしでmodを実行できます。古い版では追加の設定が必要な場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- シェルで `claude plugin install model-effort-router --marketplace cmdaltctr/model-effort-router` を実行し、Claude Codeを再起動します。TypeSafeキーを設定する場合はClaude Code内で `/plugin configure model-effort-router@model-effort-router` を実行します。キーを設定しない場合は内蔵分類器を使います。

## 変更履歴

- 2026-12-05: 初回登録
