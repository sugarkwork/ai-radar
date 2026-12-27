---
name: "OpenAI ChatKit Python SDK"
genre: "agent-framework"
url: "https://github.com/openai/chatkit-python"
repo: "openai/chatkit-python"
license: "Apache-2.0"
stars: 399
language: "Python"
created: "2025-10-04"
updated: "2026-12-02"
forks: 144
open_issues: 42
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1332
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのREADME.mdは2行・77 Bytesで、説明や手順の実質的な根拠にはならない。機能・手順の記載は公式ドキュメントで確認。Quick startのインメモリStore例はプロセス終了後の永続化と添付ファイルを扱わず、公式資料は本番用途でDB-backed Storeへの置き換えを案内している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132018144369615334"]
fetched_at: "2026-12-27T05:10:28.641617+00:00"
---

# OpenAI ChatKit Python SDK

## 出来ること

- ChatKitのPythonサーバー側SDK。ChatKitServerでリクエストを処理し、Storeでスレッドやメッセージを読み書きする構成を実装できる。公式Quick startにはReactのChatKit UIと接続する例、およびAgents SDKを使ってモデル応答をストリーミングする例がある。

## 目的・背景

- ChatKitを利用するチャットアプリのサーバー側統合用。公式ドキュメントは、単一の /chatkit エンドポイントをChatKitServerへ接続し、UIからのリクエストを処理する構成を案内している。

## 依存関係

- 公式Quick startはPythonパッケージ openai-chatkit、FastAPIを使うサーバー例、React側の @openai/chatkit-react を示す。モデル応答の例ではAgents SDKと OPENAI_API_KEY も使用する。

## 実行条件

- 公式Quick startはPythonサーバーとReact UIを別々に起動する構成を説明。UI例は localhost:8000/chatkit のサーバーエンドポイントを参照する。Quick startのインメモリStoreはプロセス稼働中のみ会話を保持し、再起動後の永続化や添付ファイル対応は含まれない。具体的なPythonバージョンやOS要件は確認した公式Quick startに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Quick startの概要手順は、スターターアプリをcloneし、chatkitディレクトリで npm install と npm run dev を実行すること。サーバー側は openai-chatkit を導入し、ChatKitServerとStoreを用意して /chatkit エンドポイントから server.process にリクエストを渡す。実モデル応答を使う例では OPENAI_API_KEY を設定し、Agents SDKのRunner.run_streamedとstream_agent_responseを利用する。

## 変更履歴

- 2026-12-27: 初回登録
