---
name: "Agentic Blender Orchestrator"
genre: "mcp-server"
url: "https://github.com/mlolson/blender-orchestrator"
repo: "mlolson/blender-orchestrator"
license: "unknown"
stars: 27
language: "Python"
created: "2026-02-03"
updated: "2026-02-10"
forks: 5
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15997
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、このリポジトリ自体のライセンスが確認できない。READMEに記載された機能・効果は作者の説明であり、独立した実機検証は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138553250022408554"]
fetched_at: "2026-12-31T19:30:47.379446+00:00"
---

# Agentic Blender Orchestrator

## 出来ること

- READMEの説明では、MCPサーバーを介して自然言語でBlenderのシーンを操作できる。一般的な55種類以上の物体寸法を使った配置、移動前の衝突確認、近接物体の問い合わせ、最大120×120セルの複数方向ASCIIフロアプランに対応するとしている。部屋の作成、メッシュ編集、マテリアル、HDRI、4種類のライト、カメラ、Eevee・Cycles・Workbenchでのレンダリングも挙げられている。これらはREADMEに記載された機能説明で、独立した実機検証結果ではない。

## 目的・背景

- READMEは、シーン理解ツールとガイドを加え、エージェントが空間関係を把握しながら会話形式で複雑なBlenderシーンを作ることを目的として説明している。

## 依存関係

- README記載の要件はBlender 4.0以降、Python 3.10以降、uv（推奨）またはpip。READMEの導入手順ではPython依存関係をインストールし、Blenderアドオンを入れて有効化し、エージェントのMCP設定を追加する。

## 実行条件

- READMEの使用手順は、Blenderを起動し、3D ViewportのNパネルからMCPタブを開いてサーバーを開始し、対応エージェントからシーンを操作する流れ。例としてAgent DesktopとClaude Code CLIの設定が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `uv venv && source .venv/bin/activate`、続けて `uv pip install -e .` を実行する。次に `python scripts/install_addon.py` でアドオンを導入し、エージェント設定の `mcpServers` に `uv --directory /path/to/blender-orchestrator run blender-mcp` を追加する。BlenderでMCPサーバーを開始して利用する。

## 変更履歴

- 2026-12-31: 初回登録
