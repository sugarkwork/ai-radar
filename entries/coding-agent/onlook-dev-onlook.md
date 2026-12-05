---
name: "Onlook"
genre: "coding-agent"
url: "https://github.com/onlook-dev/onlook"
repo: "onlook-dev/onlook"
license: "Apache-2.0"
stars: 27758
language: "TypeScript"
created: "2024-06-25"
updated: "2026-11-21"
forks: 2178
open_issues: 14
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 91009
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、デスクトップアプリの配布はmacOS向け。Windows版は待機リスト受付中、Linux向け配布物は未公開。ソースからのビルド手順はMac向け。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119602153291690004"]
fetched_at: "2026-11-22T16:06:30.647648+00:00"
---

# Onlook

> 出典の確認日時: 2026-11-22 16:05 UTC ～ 2026-11-22 16:06 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 実際のGitリポジトリ上で開発サーバーを起動し、動作中のアプリをキャンバスに表示して視覚的に編集する。接続したClaude CodeまたはChatGPT/Codexのエージェントに依頼してコードを編集でき、MCPコネクターでツールを追加できる。HTML、PNG、JPEG、PDF形式で成果物を出力できる。

## 目的・背景

- デザイナーが実際のコードを使ってウェブサイト、プロトタイプ、デザインを作成するためのオープンソースのビジュアル優先キャンバス。独自モデルは同梱せず、利用者が接続するエージェントを使う。

## 依存関係

- README記載の主な技術スタックは、デスクトップアプリがElectron、React 19、React Flow、Zustand、CodeMirror、プロジェクト実行がGitとnode-pty、ツーリングがBunとTurborepo。エージェント機能にはClaude CodeまたはChatGPT/Codexアカウントを接続する。

## 実行条件

- デスクトップアプリはmacOS（Apple SiliconまたはIntel x64）向けに配布。Windows版は準備中で待機リストを受付中、Linux向けの配布物は未公開。ソースからのビルド手順はMac向けで、READMEによればOnlookアカウントやクラウドキーは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップアプリをダウンロードして起動し、ローカルのGitリポジトリを開くかインポートする。開発サーバーを起動してキャンバスに表示し、Claude CodeまたはChatGPT/Codexを接続して変更内容を依頼する。選択したフレームをArtifactに変換し、HTML/CSSやPNGなどで出力する。

## 変更履歴

- 2026-12-05: 初回登録
