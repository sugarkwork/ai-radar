---
name: "Computer Use Sample Apps"
genre: "agent-framework"
url: "https://github.com/openai/openai-cua-sample-app"
flags: ["unverified"]
risk_notes: "生成コードはユーザー権限で実行され、OSサンドボックスは提供されない。Python版は実際のマウス・キーボードを操作する。API呼び出しにはクレジットを使用する。元投稿のAstra 6.3、月額1万ドル削減、10エージェントチームという主張は添付READMEで確認できない。"
repo: "openai/openai-cua-sample-app"
stars: 1958
forks: 450
open_issues: 64
size_kb: 643
language: "TypeScript"
created: "2025-03-11"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:09:57.565561+00:00"
---

# Computer Use Sample Apps

## 出来ること

- JavaScriptとPlaywrightによるブラウザー操作、PythonとPyAutoGUIによるデスクトップ操作のサンプルを利用できる。Responses APIを使い、予約・描画・カンバンの模擬環境で操作を試し、スクリーンショットやリプレイを確認できる。

## 目的・背景

- モデルがコードで操作を組み立て、結果を観察して修正するループの実装例。永続ランタイムで状態や補助関数を保持する設計を示す。OpenAI製品の本番ランタイムや追加の安全制御は再現していない。

## 依存関係

- Node.js 22.20.0、pnpm 10.26.0、OpenAI APIキーと設定モデルへのアクセスが必要。JavaScript版はPlaywrightを使用する。Python版はuv、Python 3.10以上（リポジトリでは3.12を固定）、PyAutoGUIを使用する。SDK例にはPlaywrightのChromium headless shellが必要。

## 実行条件

- APIキーをルートの.envまたは環境変数に設定する。環境変数が優先される。Python版はデスクトップ権限が必要で、専用セッションとプライマリーモニター前面での実行が推奨される。実際のAPI呼び出しが発生する。サービスは既定のループバックアドレスに保持し、APIキーと実行記録を公開しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、ルートで corepack enable、pnpm install --frozen-lockfile、cp .env.example .env を実行する。.envにOPENAI_API_KEYを設定する。JavaScript版は pnpm playwright:install、pnpm dev:js を順に実行する。コンソールでシナリオとプロンプトを選びStart Runを押す。結果はスクリーンショットとReplay JSONで確認する。停止にはStopを使用し、切り替え時はCtrl+Cで終了を待つ。

## 変更履歴

- 2026-12-25: 初回登録
