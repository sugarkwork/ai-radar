---
name: "OpenAI Apps SDK Examples Gallery"
genre: "mcp-server"
url: "https://github.com/openai/openai-apps-sdk-examples"
repo: "openai/openai-apps-sdk-examples"
license: "MIT"
stars: 2414
language: "TypeScript"
created: "2025-10-06"
updated: "2026-04-15"
forks: 537
open_issues: 163
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13286
archived: false
flags: ["unverified"]
risk_notes: "Chrome 142ではウィジェットUIを表示するため、README記載のとおり chrome://flags/#local-network-access-check を Disabled にしてChromeを再起動する必要があります。README記載の手順は独立した環境での再現確認をしていません。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/awe0_io/status/2121275746006229213"]
fetched_at: "2026-12-11T21:18:19.927130+00:00"
---

# OpenAI Apps SDK Examples Gallery

## 出来ること

- Apps SDKで使うUIコンポーネントと、それらをツールとして公開するMCPサーバーの実例を提供します。READMEには、リスト・カルーセル・地図・ショッピングとチェックアウトのUI、3D太陽系、認証付きツール、ウィジェット状態の共有、別のMCPツール呼び出しやホストAPI利用の例が記載されています。これらはリポジトリの説明であり、個別機能の実環境での動作は確認していません。

## 目的・背景

- READMEは本リポジトリを、自分のChatGPTアプリを作るための出発点・着想源として位置づけています。MCPサーバーがツールを公開し、構造化データや埋め込みリソースのメタデータを返し、Apps SDKクライアントがウィジェットを表示する例を示します。

## 依存関係

- README記載の前提はNode.js 18以上、pnpm（推奨）またはnpm/yarn、Python MCPサーバー用のPython 3.10以上、pre-commitです。サーバー例ごとの依存パッケージは各requirements.txtからインストールする手順です。

## 実行条件

- README記載の基本手順は、リポジトリを取得して依存関係をインストールし、pnpm run buildでウィジェット資産を生成、pnpm run serveで静的資産を配信してから、利用するMCPサーバーを起動します。ChatGPTで試す場合はdeveloper modeを有効にしてSettings > Connectorsからアプリを追加し、ローカルサーバーはngrok等で公開URLを用意する方法が記載されています。Chrome 142ではREADME記載のフラグ設定と再起動が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、pnpm install、pnpm run build、pnpm run serveを実行します。PythonのPizzazサーバーなら仮想環境を作成・有効化し、pip install -r pizzaz_server_python/requirements.txt、uvicorn pizzaz_server_python.main:app --port 8000を実行します。ChatGPTから接続するにはdeveloper modeを有効にしてConnectorsにアプリを追加し、必要に応じてngrok http 8000でローカルサーバーを公開します。これはREADME上の手順の要約で、実行確認済みではありません。

## 変更履歴

- 2026-12-11: 初回登録
