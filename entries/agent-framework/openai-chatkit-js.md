---
name: "OpenAI ChatKit JS"
genre: "agent-framework"
url: "https://github.com/openai/chatkit-js"
repo: "openai/chatkit-js"
license: "Apache-2.0"
stars: 1972
language: "TypeScript"
created: "2025-10-04"
updated: "2026-07-31"
forks: 196
open_issues: 70
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 219
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132018144369615334"]
fetched_at: "2026-12-27T05:10:55.944825+00:00"
---

# OpenAI ChatKit JS

## 出来ること

- READMEでは、チャットUIのカスタマイズ、応答ストリーミング、ツールやワークフローの統合、インタラクティブなウィジェット、ファイル・画像添付、スレッドとメッセージの管理、ソース注釈とエンティティタグ付けを機能として紹介している。これらはREADMEの説明であり、ここでは独立した動作確認はしていない。

## 目的・背景

- アプリにAIチャット体験を組み込むためのフレームワーク。READMEは、既製のチャットUIをアプリに追加し、カスタマイズできるものとして説明している。

## 依存関係

- READMEのQuickstartはReactバインディング `@openai/chatkit-react` のインストールを案内し、ページへChatKit JSスクリプトを追加する例を示す。サーバー側の例ではFastAPI、Pydantic、OpenAI Python SDKをimportしている。依存パッケージのバージョン指定はREADMEの提示内容から確認できない。

## 実行条件

- READMEにはReactコンポーネントを描画する例と、サーバーでChatKitセッションを作成してclient secretを返す例がある。OS、Node.jsやPythonのバージョン、必要なアカウント・API利用条件の詳細は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. サーバーにセッション作成エンドポイントを用意し、OpenAI SDKでChatKitセッションを作ってclient secretを返す。
2. `npm install @openai/chatkit-react` でReactバインディングを導入する。
3. README記載のCDNスクリプトをページに追加する。
4. `useChatKit` にclient secret取得処理を渡し、`ChatKit` コンポーネントを描画する。

## 変更履歴

- 2026-12-27: 初回登録
