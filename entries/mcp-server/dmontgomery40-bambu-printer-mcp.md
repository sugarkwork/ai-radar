---
name: "bambu-printer-mcp"
genre: "mcp-server"
url: "https://github.com/DMontgomery40/bambu-printer-mcp"
repo: "DMontgomery40/bambu-printer-mcp"
license: "GPL-2.0"
stars: 553
language: "TypeScript"
created: "2026-03-16"
updated: "2026-12-25"
forks: 94
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9211
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123808592784494909"]
fetched_at: "2026-12-26T02:52:28.130593+00:00"
---

# bambu-printer-mcp

## 出来ること

- READMEでは、Bambu Labプリンターの制御、STLファイルの操作、3MF印刷ワークフローをMCP互換クライアントから扱えると説明している。機能にはモデルのスケール・回転・ベッドへの配置、スライス、印刷状況や温度の確認、ジョブの一時停止・再開、AMS在庫とのフィラメント照合が含まれる。

## 目的・背景

- Bambu Labプリンターに絞ったMCPサーバー。READMEによると、OctoPrint、Klipper、Duet、Repetier、Prusa Connect、Creality Cloudの対応を取り除いた派生版。FULU OrcaSlicer-bambulabと対応プリンター・ファームウェアで使う直接LAN経路では、Bambu Studio、Bambu Connect、Bambu Cloudを使わずにスライス・印刷できると説明している。

## 依存関係

- MCP互換クライアントが必要。スライスにはBambu StudioまたはOrcaSlicerを利用でき、FULU/OrcaのCLI自動スライスにはMCP 1.1.11以降と対応するインストール済みプロファイルツリーが必要とREADMEに記載されている。スライス済みファイルの印刷にはスライサーは不要。

## 実行条件

- READMEはNode.js 24でのテストを示し、npmパッケージを`npx -y bambu-printer-mcp`で起動するstdio構成を案内している。直接LAN印刷にはプリンターとサーバーが同じローカルネットワーク上にあること、対応機種・ファームウェア、および必要なLAN設定が関係する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するエージェントに、README記載のセットアップ手順（`docs/SETUP.md`と`docs/FULU.md`）を参照して導入するよう依頼する。プリンターのモデルとLANアドレスを確認し、必要な接続情報はローカル設定に保持する。初期確認ではMCP初期化、ツール一覧、プリンター状態の取得までを行い、印刷開始や設定変更を試験に使わないようREADMEは案内している。

## 変更履歴

- 2026-12-26: 初回登録
