---
name: "pi-coding-agent-test"
genre: "eval"
url: "https://github.com/alexshpunt/pi-coding-agent-test"
repo: "alexshpunt/pi-coding-agent-test"
license: "MIT"
stars: 2
language: "TypeScript"
created: "2026-08-17"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 17
size_kb: 856
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136718747243078143"]
fetched_at: "2026-12-26T21:48:36.771538+00:00"
---

# pi-coding-agent-test

## 出来ること

- Pi Coding Agentの実プロセスを起動して、拡張機能・ツール・フックを使う統合テストを実行できます。各シナリオは独立したセッションとワークスペースを使い、実行記録や成果物を保存できます。TUIとJSONLパイプ経由のRPCに対応します。

## 目的・背景

- Piをモックせず実行し、実際のツール実行や拡張機能の挙動を検証するテスト用パッケージです。READMEでは、テストの初期プロンプトと台本化したassistant応答を制御しつつ、ツール実行や拡張機能の挙動は偽装しないと説明しています。

## 依存関係

- Node.js 22.19以上と、PATHから実行できるPiのインストールが必要です。ブラウザfixtureを使う場合は、パッケージ導入だけではChromiumが入らないため、対応するPlaywrightのChromiumを別途インストールします。

## 実行条件

- npmで開発用依存パッケージとして導入し、Vitest、Jest、Mocha、node:test、Playwright Testなどから利用できます。READMEはTUIを既定のtransport、RPCをJSONLパイプ経由のtransportとして説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install --save-dev pi-coding-agent-test` を実行します。
2. Node.js 22.19以上と、PATH上で実行できるPiを用意します。
3. 利用するテストランナーからパッケージのTypeScript APIまたは `pi-test` CLIを使ってテストを作成・実行します。README掲載のデモ統合テストは、チェックアウト内で `npm run test:examples` を実行します。

## 変更履歴

- 2026-12-26: 初回登録
