---
name: "After Effects MCP Server"
genre: "mcp-server"
url: "https://github.com/DaxPerera/after-effects-mcp"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象はDaxPerera/after-effects-mcpだが、READMEのクローン先はDakkshin/after-effects-mcpを指している。対象リポジトリとREADMEの対応関係を確定できない。 対象URLはDaxPerera/after-effects-mcpだが、READMEのクローン手順はDakkshin/after-effects-mcpを指しており、README内のリポジトリ参照に食い違いがある。対象リポジトリとREADMEの対応関係は確認できていない。"
repo: "DaxPerera/after-effects-mcp"
stars: 1090
forks: 185
open_issues: 28
size_kb: 95
language: "JavaScript"
created: "2025-04-12"
updated: "2026-04-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2133189183967527219"]
fetched_at: "2026-12-26T07:13:06.574702+00:00"
---

# After Effects MCP Server

## 出来ること

- READMEによると、MCP経由でAfter Effectsのコンポジション、レイヤー、マスク、キーフレーム、エクスプレッションなどを操作できる。テキスト・シェイプ・カメラ・ヌル等の作成や、レイヤーの複製・削除にも対応すると記載されている。

## 目的・背景

- AIアシスタントや他のアプリケーションから、標準化されたプロトコルを通してAfter Effectsを操作するMCPサーバーとして説明されている。投稿文ではモーションデザイン用のスキル集として紹介されているが、READMEの記載はAfter Effects操作用サーバーであり、スキル学習機能は確認できない。

## 依存関係

- README記載の前提条件はAdobe After Effects 2022以降、Node.js 14以降、npmまたはyarn。

## 実行条件

- READMEの手順では依存関係をインストールしてビルドし、After Effects用ブリッジをインストールする。MCPサーバーを起動し、After EffectsでMCP Bridge Autoパネルを開いて自動実行を有効にする。対応クライアントの詳細やOS別の条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順に、リポジトリを取得し、`npm install`、`npm run build`、`npm run install-bridge`を実行する。MCP設定にビルド済み`build/index.js`のパスを指定し、`npm start`で起動した後、After EffectsでMCP Bridge Autoパネルを開いて「Auto-run commands」を有効にする。

## 変更履歴

- 2026-12-26: 初回登録
