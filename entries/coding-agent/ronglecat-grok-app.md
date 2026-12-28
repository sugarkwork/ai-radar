---
name: "Grok App"
genre: "coding-agent"
url: "https://github.com/RongleCat/grok-app"
repo: "RongleCat/grok-app"
license: "MIT"
stars: 1582
language: "TypeScript"
created: "2026-07-23"
updated: "2026-12-24"
forks: 204
open_issues: 3
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 50453
archived: false
flags: ["unverified"]
risk_notes: "投稿者はMacとWindows x86対応、第三者モデル接続を述べている。README抜粋では対応OSにLinuxも掲げる一方、第三者モデル接続の具体的な対応範囲は確認できない。全エージェント機能にはGrok Build CLIのインストールとサインインが必要。機能・対応条件はREADME記載に基づき、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2125380193254781324"]
fetched_at: "2026-12-28T07:41:56.035281+00:00"
---

# Grok App

## 出来ること

- READMEでは、Grok Build CLI（`grok agent stdio`）とACPプロトコルを使う非公式デスクトップ作業環境として説明されている。複数プロジェクトの管理、エージェントとのリアルタイム対話、CodeMirror 6によるファイル編集とGit差分確認、画像・動画等のプレビュー、MCPサーバーやプラグインの管理、定期タスク、複数のIMサービスとの連携、カスタムリレー設定を備えると記載。内蔵モデルバックエンドはなく、チャット推論・ツール実行・権限処理はインストール済みGrok CLIを通じて行う。

## 目的・背景

- ローカルのGrok Build CLIを使うデスクトップ作業環境として公開されている。xAI公式製品ではないとREADMEに明記されている。

## 依存関係

- 完全なエージェント機能にはGrok Build CLIのインストールとサインインが必要。UIのみの開発実行では`GROK_APP_ACP=mock`を利用できるとREADMEに記載。

## 実行条件

- READMEはmacOS、Windows、Linuxをプラットフォームとして掲げ、Tauri 2を使用すると記載。ビルド済みインストーラーは公式サイトまたはGitHub Releasesから入手できる。抜粋では個別OS・CPUごとの必要条件までは確認できない。

対応言語: 組み込みUI言語はEN、ZH、JA、KO、DE、FR、RU、ES、PT-BR、IT、ID、TA、UK、FIL、ZH-TW。（出典: https://github.com/RongleCat/grok-app）
日本語対応: UIに日本語（JA）を含む。これはUIの言語対応を示し、エージェントの入出力言語を保証する記載ではない。（出典: https://github.com/RongleCat/grok-app）

## 最短手順

- READMEのQuick Startでは、公式サイトまたはGitHub Releasesから対象プラットフォーム用のビルド済みパッケージを取得する案内がある。完全なエージェント機能を使うにはGrok Build CLIをインストールしてサインインする。

## 変更履歴

- 2026-12-28: 初回登録
