---
name: "fast-compact"
genre: "coding-agent"
url: "https://github.com/NodarDavituri/fast-compact"
repo: "NodarDavituri/fast-compact"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-09-26"
updated: "2026-12-06"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 12
size_kb: 458
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度、ベンチマーク、Jevによる選別効果は作者側の報告で、独立検証は確認していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133193140974538816"]
fetched_at: "2026-12-25T23:29:17.711764+00:00"
---

# fast-compact

## 出来ること

- Claude Codeで`/fc`または`/fast-compact`を実行し、古いツール出力や長いツール入力を短縮できます。ツール呼び出し自体やユーザー・Claudeの文章は削除せず、切り詰めた出力の全文をファイルに保存します。Jevを設定すると古い出力のうち残すものを選別できます。

## 目的・背景

- 会話そのものを要約せずに、すでに参照した古いツール出力を短縮してコンテキストを空けるプラグインです。READMEでは、会話の要約が必要な場合はClaude Code標準の`/compact`を使うと案内しています。

## 依存関係

- Claude Codeとfunction hooksが必要です。Jevによる選別は任意で、OpenRouterまたはTypeSafeのAPIキーを設定できます。キーを設定しない場合も動作するとREADMEに記載されています。

## 実行条件

- READMEではClaude Codeのfunction hooksを有効にし、再起動後に`/fc`を実行する手順を案内しています。function hooksはearly-accessのプラグイン機能と記載され、Claude Code 2.1.283、2.1.296、2.1.300でテストしたとのことです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順:
```sh
claude plugin marketplace add NodarDavituri/fast-compact
claude plugin install fast-compact@fast-compact
```
`~/.claude/settings.json`の`env`に`"CLAUDE_CODE_ENABLE_FUNCTION_HOOKS": "1"`を設定し、Claude Codeを再起動して`/fc`を実行します。Jevを使う場合はOpenRouterまたはTypeSafeのキーも設定します。

## 変更履歴

- 2026-12-25: 初回登録
