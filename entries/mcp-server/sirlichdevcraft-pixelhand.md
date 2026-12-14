---
name: "PixelHand"
genre: "mcp-server"
url: "https://github.com/SirLichDevCraft/PixelHand"
repo: "SirLichDevCraft/PixelHand"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-10-19"
updated: "2026-10-20"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 3178
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、ローカル/APIモデルによるライブのアート品質評価は未完了とされている。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/alexokita/status/2121532014977507827"]
fetched_at: "2026-12-14T12:36:37.745108+00:00"
---

# PixelHand

## 出来ること

- READMEによると、PixelHandはMCP、CLI、JavaScriptからスプライト、アニメーション、ゲームアートを作成するエンジン。名前付きピクセルマップ、形状・塗り・輪郭・マスク編集、パレットやスタイル設定、方向別アニメーション、タイル・環境構成、ネイティブサイズのレンダーや差分などのレビュー機能を提供すると説明されている。これらはREADMEの機能説明であり、独立した動作検証ではない。

## 目的・背景

- READMEは、編集可能なピクセルソースを保持し、変更を確認・修正して保存できる、AIエージェント向けのピクセルアートエンジンと説明している。README中の作例はエンジンを使って制作・反復した例で、自律モデルのベンチマーク結果ではないと明記されている。

## 依存関係

- READMEによると、コアの実行時依存関係はない。

## 実行条件

- READMEに記載された条件はNode.js 20.3以降とGit。README記載の作例実行では、パッケージのインストールやAPIキーは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/SirLichDevCraft/PixelHand.git`、`cd PixelHand`、`node examples/lantern.js`。例では `out/lantern-example/` にプロジェクト、PNG、レビュー画像を作成するとREADMEに記載されている。MCP接続例では、エージェント側の設定に `command: node`、`args: ["/absolute/path/to/PixelHand/src/mcp.js"]`、`env: {"PIXELHAND_TOOLSET":"core"}` を設定する。

## 変更履歴

- 2026-12-14: 初回登録
