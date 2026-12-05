---
name: "DSH QA"
genre: "eval"
url: "https://github.com/ZSeven-W/dsh-qa"
repo: "ZSeven-W/dsh-qa"
license: "MIT"
stars: 13
language: "JavaScript"
created: "2026-08-31"
updated: "2026-09-24"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 2853
archived: false
flags: ["unverified"]
risk_notes: "このREADME抜粋にはrequired_factsのうち stars、forks、created、pushed、commits_30d、commits_90d、license の確認用引用が含まれていない。入力のmeasured値は反映したが、一次READMEでの裏付けは確認できていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:22:56.685661+00:00"
---

# DSH QA

> 出典の確認日時: 2026-11-22 13:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DeepSeek Harness向けに、エージェントがアプリを操作して調査し、証拠に基づく確認結果を記録する。探索した操作経路を決定的なReplayシナリオとして書き出し、各ステップの再観察とアサーションを行う。レポートはJSON、Markdown、JSONL形式。Browser、Computer、iOS、Androidの各ドライバーを利用する。

## 目的・背景

- 実アプリの探索で確認した操作を、リリースごとに再実行できるQAシナリオにするためのオーケストレータープラグイン。READMEは、テストした範囲の証拠を全アプリ対応の保証とみなさず、未確認のカバレッジを成功扱いしない設計を説明している。

## 依存関係

- QAパッケージ単体にはドライバーが含まれず、利用するプラットフォームのドライバーパッケージを別途インストールする。ブラウザーはChrome／Edge／Chromium、ComputerはmacOSとビルド済みHelperおよびAccessibility・Screen Recording権限、iOSはmacOS・Xcode・明示的なデバイスID、Androidはadbと明示的なデバイスIDが必要。

## 実行条件

- README記載の要件はNode.js 24.11.0以降。ホストからプラグインまたはstdio MCPサーバーを読み込む設定が必要。Computer利用時のHelperは利用者がビルドして権限を付与する。iOS／Androidのセッションには明示的なデバイスIDが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、@zseven-w/dsh-qaと利用するプラットフォームのドライバーをnpmでインストールし、ローカルブラウザーがある環境では `node node_modules/@zseven-w/dsh-qa/scripts/run-example.mjs` を実行する。READMEによると、同梱例はローカルのWeb fixtureで2ステップのheadless replayを行い、JSON／Markdown／JSONLレポートを生成する。

## 変更履歴

- 2026-12-05: 初回登録
