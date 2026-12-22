---
name: "BotArk"
genre: "agent-framework"
url: "https://github.com/qybaihe/botark"
repo: "qybaihe/botark"
flags: ["unverified"]
risk_notes: "アカウント分離、プロキシの障害時遮断、暗号化、重複送信防止の保証は作者の説明。各サービスの利用規約への適合性は未確認。"
stars: 416
forks: 61
open_issues: 12
size_kb: 29493
language: "TypeScript"
created: "2026-11-03"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134136723554570685"]
fetched_at: "2026-12-22T14:09:44.040668+00:00"
---

# BotArk

## 出来ること

- READMEによると、Grok Bot、Google Antigravity、ChatGPT Dot、Meta Muse、Hark、Hermesを同じデスクトップから利用できる。協調ルームでは自動ラウンドテーブルと手動メンションを切り替えられる。ローカルフォルダーの許可リスト、MCPツール呼び出しの承認、成果物の一覧表示も説明されている。

## 目的・背景

- 複数のAIサービスやブラウザープロファイルを切り替える作業をまとめ、エージェント間のレビューや引き継ぎを一つの画面で管理するためのワークスペース。

## 依存関係

- 接続先の各AIサービスを利用するための認証情報が必要。READMEはブラウザー認証、トークン、Cookie、JSON、APIキーの入力方法を説明している。Slack連携にはSlack Appのxapp-とxoxb-トークンが必要。開発用依存パッケージの一覧は添付READMEの取得範囲では不明。

## 実行条件

- macOS（Apple Silicon / Intel）とWindows 10/11 x64向けの配布先が案内されている。サービスごとの利用条件や料金は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのReleasesリンクからOSに合う配布版を選ぶ。
2. 対象サービスの認証を行い、必要なアカウントを追加する。
3. Multi-Agent Collaboration Roomsで参加エージェントを選び、自動または手動の引き継ぎを設定する。
4. ローカル資料を使う場合はWorkspaceで対象フォルダーを許可し、必要に応じてMCP設定にサーバーを追加する。

## 変更履歴

- 2026-12-22: 初回登録
