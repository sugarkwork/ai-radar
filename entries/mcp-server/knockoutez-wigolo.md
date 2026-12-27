---
name: "wigolo"
genre: "mcp-server"
url: "https://github.com/KnockOutEZ/wigolo"
repo: "KnockOutEZ/wigolo"
license: "unknown"
stars: 5750
language: "TypeScript"
created: "2026-04-12"
updated: "2026-12-26"
forks: 497
open_issues: 69
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 49359
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・ローカル保存・APIキー不要という説明は作者側の記述で、独立した動作確認は未実施。research、agent、search format=answerで完成した要約回答を生成するにはLLMプロバイダー設定が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131893145801736491"]
fetched_at: "2026-12-27T06:46:10.529197+00:00"
---

# wigolo

## 出来ること

- READMEでは、AIエージェント向けにWeb検索、URL取得、クロール、情報抽出、キャッシュ、類似ページ検索、調査を提供すると説明している。MCPサーバー、REST/MCPエンドポイント、SDK組み込みとして利用できる。search・fetch・crawl・extract・cache・find-similarはAPIキー不要と記載。

## 目的・背景

- エージェントがWeb関連の情報収集を行うための共通の入口を提供するプロジェクト。READMEはローカル優先の設計を掲げ、データが ~/.wigolo/ の外へ出ないと説明している。この保存・通信に関する説明はREADME上の作者側の主張。

## 依存関係

- Node.js 22以上。初期化時にブラウザーエンジンとオンデバイスモデルをダウンロードするとREADMEに記載。

## 実行条件

- macOS、Linux、Windowsに対応とREADMEに記載。空きディスク容量は約1.5 GB。MCPクライアント、エージェントフレームワーク、セルフホスト環境などから接続できると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 基本導入は `npx wigolo init`。Claude CodeとCursorの設定も同時に行う例は `npx wigolo init --agents=claude-code,cursor`。状態確認は `npx wigolo doctor`。research、agent、search format=answerで要約回答を利用する場合はLLMプロバイダーを設定する。

## 変更履歴

- 2026-12-27: 初回登録
