---
name: "KritaPilot"
genre: "mcp-server"
url: "https://github.com/jowinjohnchemban/kritapilot"
flags: ["unverified"]
risk_notes: "README記載の機能・対応条件は作者の説明に基づき、独立した動作確認はしていません。"
repo: "jowinjohnchemban/kritapilot"
stars: 22
forks: 2
open_issues: 0
size_kb: 1277
language: "Python"
created: "2026-11-06"
updated: "2026-11-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 72
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136951438597136846"]
fetched_at: "2026-12-26T23:39:56.746303+00:00"
---

# KritaPilot

## 出来ること

- READMEによると、Krita上で描画、画像編集、レイヤー操作、アニメーション・動画編集などを行うMCPサーバーとAI Chatプラグインです。MCP接続はstdioまたはHTTP、Kritaプラグインとの接続は127.0.0.1とトークンを使う構成と説明されています。

## 目的・背景

- AIクライアントからKritaのキャンバスを操作し、編集可能なレイヤー上で制作・編集を行う用途を掲げています。READMEは、Krita本来のブラシや各種ツールを使う機能と、任意の画像モデルを利用する機能を説明しています。

## 依存関係

- README記載では、実行にはKritaとKritaPilotのKritaプラグインが必要です。外部画像モデルやAIプロバイダーを使う機能は、それぞれの接続先・設定に依存します。

## 実行条件

- READMEのバッジにはKrita 5.3.4でテスト済みとあります。Python対応版の詳細、OS別条件、各プロバイダーの認証・利用条件は、提示されたREADME本文だけでは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの構成説明に従い、Kritaを起動してKritaPilotプラグインへ接続し、MCPクライアントからstdioまたはHTTPでKritaPilotを利用します。個別のインストール・初期設定手順は、提示されたREADME本文の範囲では確認できません。

## 変更履歴

- 2026-12-26: 初回登録
