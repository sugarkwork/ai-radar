---
name: "GemBridge"
genre: "mcp-server"
url: "https://github.com/mingzi206-gh/GemBridge"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は `uvx --refresh gembridge up` の一行で起動し設定不要と説明する一方、READMEのQuickstartは `uvx gembridge up` とし、クラウドクライアント接続にはHTTPSエンドポイントが必要としている。投稿コマンドや設定不要の適用条件はREADMEで確認できない。 投稿は `uvx --refresh gembridge up` の一行で使えると述べるが、READMEのQuickstartでは `uvx gembridge up` に加えてクラウドクライアント向けHTTPSエンドポイントが必要とされる。投稿のコマンドと「設定不要」という説明の対象条件は確認できない。実用性・再現性は未確認。"
repo: "mingzi206-gh/GemBridge"
stars: 786
forks: 83
open_issues: 4
size_kb: 9440
language: "Python"
created: "2026-12-06"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mingzi206/status/2135042110067978365"]
fetched_at: "2026-12-22T06:04:13.652346+00:00"
---

# GemBridge

## 出来ること

- 公式READMEは、Gemini Web、Claude Web、Meta MuseなどのクラウドAIクライアントからHTTPS経由でローカルリポジトリを読み書き・テストし、ローカルのコーディングエージェントへ引き継ぐツールとして説明している。ローカルおよびリモートのMCPサーバーをまとめるハブや、フォルダーを選ばないPure MCP Hub Routerモードも記載されている。投稿者はGeminiデスクトップ／ウェブからローカルMCPやskillを使えること、複数のコーディングツールをまとめられること、複数手順の実行やスクリーンショット・OCRの返却などを主張している。これらの効果は投稿者の説明であり、独立した動作確認はしていない。

## 目的・背景

- クラウドAIのウェブクライアントとローカル作業環境をMCP経由でつなぎ、ローカルのリポジトリや開発ツールを利用可能にする目的のプロジェクト。READMEは権限プロファイル、スナップショットとロールバック、認可用ペアリングコードなどの機能を説明している。

## 依存関係

- READMEによるとコア依存は `starlette` と `uvicorn` の2つ。Office形式対応の任意依存として `gembridge[office]` が案内されている。

## 実行条件

- README記載の実行条件はPython 3.11以上。クラウドクライアントから接続するにはHTTPSエンドポイントが必要で、READMEはcloudflared、Tailscale Funnel、または独自のリバースプロキシを例示している。READMEのQuickstartコマンドは `uvx gembridge up`。

対応言語: READMEはGemini Web、Claude Web、Meta Museを接続先として記載。自然言語入力・出力の対応範囲は不明。（出典: https://github.com/mingzi206-gh/GemBridge）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `uvx gembridge up` を実行する。初回はブラウザーでローカルの `/ui` Setup Wizardが開き、ワークスペースとセキュリティプロファイルを選ぶ。READMEにはフォルダー選択を省略してPure MCP Hub Routerモードにする選択肢もある。クラウドクライアントへ接続する場合はHTTPSの `/mcp` URLを登録し、`/ui` または `gembridge pair` で2分間有効なペアリングコードを生成して認可する。

## 変更履歴

- 2026-12-22: 初回登録
