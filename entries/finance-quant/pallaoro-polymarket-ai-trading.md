---
name: "Polymarket AI Trader"
genre: "finance-quant"
url: "https://github.com/pallaoro/polymarket-ai-trading"
flags: ["unverified"]
risk_notes: "paper tradingの成績や戦略の有効性は独立検証されていない。READMEによると実取引は未実装で、CLOB relayer連携と監査が完了するまで実行できない。 GitHub APIでライセンスを確認できていません。"
repo: "pallaoro/polymarket-ai-trading"
stars: 2
forks: 1
open_issues: 0
size_kb: 65
language: "TypeScript"
created: "2026-06-08"
updated: "2026-06-08"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135080360077881846"]
fetched_at: "2026-12-22T00:19:24.103158+00:00"
---

# Polymarket AI Trader

## 出来ること

- 公式READMEの説明では、Polymarketの公開Gamma APIから市場データを取得し、市場品質スコア、mean-reversionシグナル、OpenRouter経由のLLM判定、fractional-Kelly sizingを使ってpaper-trading台帳を更新する。ポジションのmark-to-marketと市場解決時のsettlementも扱う。これらはREADME記載の機能であり、収益性や独立した動作検証を示すものではない。

## 目的・背景

- READMEは、戦略を調査・調整・拡張するための研究用基盤として説明している。また、paper tradingを既定とし、実取引は意図的に未実装としている。

## 依存関係

- README記載の構成はReact、Vite、Tailwind CSS、Hono、Cloudflare Workers、D1（SQLite）、`@clawnify/db`、OpenRouter。市場データにはPolymarket Gamma APIを使う。AI機能には`OPENROUTER_API_KEY`が必要で、量的戦略はキーなしでも動くとの説明。

## 実行条件

- READMEではNode ≥ 22を要求している。ローカル起動は`pnpm install`の後に`pnpm dev`。AI機能をローカルで使う場合は、gitignore対象の`.dev.vars`に`OPENROUTER_API_KEY`を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのLocal development手順に従い、リポジトリで`pnpm install`を実行し、続けて`pnpm dev`を実行する。READMEによると、ダッシュボードは`:5173`、Wranglerは`:8787`で動作する。ローカルでAI機能を使う場合は`.dev.vars`に`OPENROUTER_API_KEY`を設定する。実行確認は未実施。

## 変更履歴

- 2026-12-22: 初回登録
