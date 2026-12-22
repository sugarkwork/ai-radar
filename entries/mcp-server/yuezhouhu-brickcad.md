---
name: "brickcad"
genre: "mcp-server"
url: "https://github.com/yuezhouhu/brickcad"
repo: "yuezhouhu/brickcad"
stars: 23
forks: 1
open_issues: 0
size_kb: 148284
language: "Python"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135284213469573364"]
fetched_at: "2026-12-22T08:02:20.609061+00:00"
---

# brickcad

## 出来ること

- 公式READMEによると、brickcadはAIエージェントがLEGOモデルを設計するためのCADで、部品の接続や衝突のフィードバック、機構の動作確認、組み立て説明書・部品リスト・LDrawファイルの出力を提供する。MCPサーバーとして動作し、Claude Code、CodexなどMCP対応エージェントから利用できる。これらはREADMEに記載された機能説明。

## 目的・背景

- READMEは、エージェントが部品を配置した際に、接続先や衝突、組み立て可能性についてフィードバックを得られるようにすることを説明している。

## 依存関係

- README記載の手動セットアップにはPython 3.12以降、git、curl、unzipが必要。Linuxでは画像表示用にOpenGL、ARM環境ではC++コンパイラも必要とされる。ブートストラップ処理は部品ライブラリ約780 MBを取得する。

## 実行条件

- READMEの案内ではmacOSまたはLinuxが対象。セットアップ後、指定した作業ディレクトリでエージェントを起動して利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `git clone https://github.com/yuezhouhu/brickcad`、`cd brickcad`、`scripts/bootstrap.sh`、`uv venv --python 3.13 .venv`、`uv pip install --python .venv/bin/python -e .`、`.venv/bin/brickcad setup --target ~/my-models --apply`。Codex向けには最後のコマンドに`--client codex`を追加する。`--apply`を省くと書き込み内容を確認できるとREADMEにある。

## 変更履歴

- 2026-12-22: 初回登録
