---
name: "Gemini API CLI (gemini-api)"
genre: "coding-agent"
url: "https://github.com/google-gemini/gemini-api-cli"
repo: "google-gemini/gemini-api-cli"
license: "Apache-2.0"
stars: 1166
language: "Go"
created: "2026-04-29"
updated: "2026-11-24"
forks: 124
open_issues: 49
commits_30d: 68
commit_cadence: "daily"
commits_90d: 100
size_kb: 3059
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/makenki_ai/status/2124800257506890162"]
fetched_at: "2026-11-24T01:30:39.186980+00:00"
---

# Gemini API CLI (gemini-api)

> 出典の確認日時: 2026-11-24 01:29 UTC ～ 2026-11-24 01:30 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、gemini-apiはシェルからGeminiのテキスト・推論モデル、画像・音声・音楽・動画生成、PDF・画像・音声・動画・CSV・テキストファイルの分析、音声・動画の文字起こし、および管理エージェントを利用するCLIです。生成メディアはファイルに保存でき、出力はJSONやTOONにもできます。dry-runは入力を検証して認証情報を伏せたHTTPリクエストを表示し、ネットワーク通信やOSキーチェーンの読み取りを行わないとREADMEに説明されています。これらはREADME記載の機能説明で、独立した動作検証ではありません。

## 目的・背景

- 既存のコーディングエージェントやアシスタントにGemini APIのモデル・メディア機能・管理エージェントをシェル経由で提供するためのCLIです。READMEは、エージェントが作業を計画し、CLIがGemini機能への接続を担う構成と説明しています。

## 依存関係

- 利用にはGemini APIキーが必要です。開発版mainのビルドにはGo 1.26.10以降が必要とREADMEに記載されています。

## 実行条件

- macOS、Linux、Windows向けの単一Goバイナリとして案内されています。API呼び出しにはGoogle AI Studioで作成したAPIキーをシェルまたはエージェントのサブプロセス環境に設定します。Go installまたはOS別のインストール手順、GitHub Releasesの事前ビルドバイナリが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のOS別インストール、Go install、またはGitHub Releasesのバイナリでgemini-apiを導入します。2. `GEMINI_API_KEY`を設定するか、`gemini-api configure --api-key`で設定します。3. `gemini-api generate "Hello from my agent" --dry-run`でローカル検証し、APIを呼び出すときは`--dry-run`を外します。画像生成は`gemini-api image "A friendly robot mascot for a developer tool" --out ./assets/`の例があります。

## 変更履歴

- 2026-12-05: 初回登録
