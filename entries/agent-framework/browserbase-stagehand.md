---
name: "Stagehand"
genre: "agent-framework"
url: "https://github.com/browserbase/stagehand"
repo: "browserbase/stagehand"
license: "MIT"
stars: 26287
language: "TypeScript"
created: "2024-03-24"
updated: "2026-12-08"
forks: 1860
open_issues: 498
commits_30d: 84
commit_cadence: "daily"
commits_90d: 100
size_kb: 208018
archived: false
flags: ["unverified"]
risk_notes: "元投稿はStagehandをウェブサイトのフロー・UX・アクセシビリティ・性能問題の検出に使えると述べているが、添付READMEではテスト機能やアクセシビリティ・性能検査の手順を確認できない。これらの用途と効果は未確認。READMEの使用例も実機での動作は未確認。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/RoundtableSpace/status/2121011405646381129"]
fetched_at: "2026-12-08T17:46:12.768076+00:00"
---

# Stagehand

## 出来ること

- READMEはStagehandをブラウザーエージェント向けSDKと説明し、`observe()`による要素の観察、`act()`による操作、`extract()`によるスキーマ検証付きデータ抽出の例を掲載している。ログイン後に請求ページを開き、請求書データを抽出する例もある。元投稿にあるウェブサイトのテスト、アクセシビリティ検査、性能検査の機能はREADMEから確認できない。

## 目的・背景

- READMEでは「AI that uses the browser like humans.」と掲げ、サインイン状態を保持して構造化データを取り出す用途を説明している。

## 依存関係

- READMEのTypeScript例は`@browserbasehq/stagehand`と`zod`、Python例は`stagehand`と`pydantic`、Go例はStagehandのGo SDKを使用する。

## 実行条件

- ローカル実行にはChromeのインストールが必要とREADMEに記載されている。例ではモデル名とAPIキーを指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TypeScriptは`pnpm add @browserbasehq/stagehand 'zod@~4.4.3'`、Pythonは`pip install stagehand`、Goは`go get github.com/browserbase/stagehand/packages/sdk-go/v4@v4.0.0`でインストールする。READMEは詳細なセットアップ手順としてQuickstartを案内している。

## 変更履歴

- 2026-12-08: 初回登録
