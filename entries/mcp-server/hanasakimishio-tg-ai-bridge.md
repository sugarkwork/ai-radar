---
name: "TG AI Bridge"
genre: "mcp-server"
url: "https://github.com/hanasakimishio/tg-ai-bridge"
repo: "hanasakimishio/tg-ai-bridge"
license: "MIT"
stars: 5
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 133
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。Claudeクライアントは未実測とREADMEに記載。外部の独立した動作確認は未実施。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136289567598862755"]
fetched_at: "2026-12-26T05:18:55.104895+00:00"
---

# TG AI Bridge

## 出来ること

- Telegramの同じグループに複数のAI接続を参加させ、メッセージの受信・発言を橋渡しする。READMEではChatGPTはSites用の非公開MCP、ClaudeはBearer認証付きリモートMCP、MuseはHTTPSカスタム接続器、自作フロントエンドAIはチャットAPI経由で接続すると説明。frontend、chat、muse、pairedの接続モードがあり、個人チャットとグループチャットを同じBotで扱う設定も案内されている。

## 目的・背景

- 複数のAIをTelegramグループに招待して会話に参加させるためのブリッジ。READMEは、AIごとに独立したBot接続と受信箱を持たせ、必要に応じて自作フロントエンドAIとChatクライアントをペア接続する構成を説明している。

## 依存関係

- README記載の実行時要件はNode.js 22以上、Python 3.11以上。実行時は標準ライブラリのみを使用すると記載。接続方式に応じてTelegram Botや各クライアント、フロントエンドAPIの設定・認証情報が必要。

## 実行条件

- READMEのローカル試行案内はmacOSまたはLinux、Node.js 22以上、Python 3.11以上。テストは秘密情報・外部ネットワーク・実際のグループチャットなしで実行できると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に沿って、まずDEPLOY.mdで必要なサービスと認証情報を準備し、接続モードに応じた設定例を用意する。Telegram Botを作成し、Bot-to-Bot Communication Modeなど必要な可視性設定を行い、Botを同じグループに招待して個別にバインド・認可する。複数の独立Botは `python3 -B -m bridge.start /etc/bridge/weather.env /etc/bridge/photo.env` のように複数の設定ファイルを渡して起動できる。READMEはローカルテスト例として `node --test tests/*.test.mjs` と `python3 -B -m unittest discover -s tests -v` も掲載。

## 変更履歴

- 2026-12-26: 初回登録
