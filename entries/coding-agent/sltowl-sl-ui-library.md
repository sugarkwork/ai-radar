---
name: "SL UI Library"
genre: "coding-agent"
url: "https://github.com/SLtowl/sl-ui-library"
repo: "SLtowl/sl-ui-library"
stars: 67
forks: 6
open_issues: 2
size_kb: 31833
language: "JavaScript"
created: "2026-09-10"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 30
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136304677390102710"]
fetched_at: "2026-12-25T04:46:12.675340+00:00"
---

# SL UI Library

## 出来ること

- READMEによると、ボタン、入力、トグル、メニュー、ナビゲーションなど10カテゴリ、529のUIコンポーネントを提供。HTML、CSS、JavaScript、React、Next.js向けのソースを取得できる。Codex、Claude Code、Hermes Agentとの連携手順がある。

## 目的・背景

- 既存のUIコンポーネントを再利用し、AIコーディングエージェントに元ソースと指定形式の手順を参照させるためのライブラリ。READMEは色変更、アニメーション、キーボード操作を含む利用例を示している。

## 依存関係

- READMEによると、Vanilla形式の出力には実行時依存関係、外部フォント、外部アイコンライブラリが不要。ReactとNext.jsでは利用先アプリのフレームワーク実行環境を使用する。付属CLIはNode.js 22以上を要求する。

## 実行条件

- CodexまたはClaude Codeへの導入には各アプリが必要。Hermes連携にはHermes Agent、Git、Node.js 22以上が必要。READMEではインストール後のソース利用はオフライン対応とし、AIホスト側の接続要件は別途適用されると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでは `codex plugin marketplace add SLtowl/sl-ui-library`、続いて `codex plugin add sl-ui-library@sl-ui-library` を実行する。新しいタスクを開始して使用するコンポーネントと配色を指定する。単体の書き出しは取得済みリポジトリで `node component.mjs like ./my-button` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
