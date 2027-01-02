---
name: "mcp-cinema4d"
genre: "mcp-server"
url: "https://github.com/kumoproductions/mcp-cinema4d"
repo: "kumoproductions/mcp-cinema4d"
stars: 38
forks: 1
open_issues: 3
size_kb: 1128
language: "TypeScript"
created: "2026-04-18"
updated: "2026-10-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139006228571226158"]
fetched_at: "2027-01-02T08:24:31.942284+00:00"
---

# mcp-cinema4d

## 出来ること

- MCPクライアントから実行中のCinema 4Dへ接続し、シーン階層やパラメーターの調査、オブジェクト編集、カメラ・Take・レンダー設定、キーフレーム、Redshiftノードマテリアル、Xpressoリグなどを扱う。公式READMEは複数の編集をまとめてundoできることと、複数のCinema 4Dプロセスへの接続も説明している。

## 目的・背景

- MCPクライアントとCinema 4D間を、Node.jsのMCPサーバーとCinema 4D内のPythonブリッジプラグインで接続するコミュニティプロジェクト。READMEによると、Cinema 4D 2026.4以降にはMaxon公式MCPサーバーが組み込まれており、本プロジェクトは2026.0〜2026.3、複数プロセス接続、またはオープンソース実装を必要とする場合の選択肢として案内されている。

## 依存関係

- MCPサーバーとCinema 4D内のブリッジプラグインの両方が必要。MCPサーバーはNode.jsで動作し、Cinema 4Dが起動している必要がある。

## 実行条件

- README記載の前提はCinema 4D 2026.0.0以降、Node.js 24以降。MCPクライアントはstdio対応のものを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからブリッジプラグインのZIPを取得し、展開した `cinema4d_mcp_bridge/` フォルダーをCinema 4Dのプラグインディレクトリへ配置する。2. Cinema 4Dを起動または再起動し、コンソールにブリッジの待受開始が表示されることを確認する。3. READMEのCLI例でMCPサーバーのpingを確認し、利用するMCPクライアントへサーバーを登録する。トークンはMCPサーバー側とCinema 4D起動環境の両方に設定する。

## 変更履歴

- 2027-01-02: 初回登録
