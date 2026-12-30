---
name: "spritemcp"
genre: "mcp-server"
url: "https://github.com/GrimmReaper0/spritemcp"
repo: "GrimmReaper0/spritemcp"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-13"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 916
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138092715992903728"]
fetched_at: "2026-12-30T09:01:05.120763+00:00"
---

# spritemcp

## 出来ること

- READMEによると、`list_archetypes` と `list_palettes` で組み込み素材の一覧を取得し、`render_spritesheet` でスプライトシートPNGとJSONフレームアトラスを書き出せる。READMEは6種のアニメーション状態、計28フレーム、3種のキャラクターアーキタイプ、7種のパレット、`selout`・黒・アウトラインなしの設定を説明している。Godot、Unity、Phaser等で利用できる形式としてアトラスを案内している。

## 目的・背景

- AIコーディングエージェントから、2Dピクセルアートのスプライトシートやゲームアニメーションを扱うためのMCPサーバー。READMEは、拡散画像のグリッドずれや画像APIへの依存を避け、ローカルで整列済みの素材を生成する用途を掲げている。

## 依存関係

- READMEではnpm依存関係なし、Node.js標準機能のみ（`node:zlib`を含む）と説明されている。

## 実行条件

- README記載の条件はNode.js 18以上。MCPクライアント設定で`node`を起動し、`./mcp/spritemcp-server.mjs`を引数に指定する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPクライアントの設定ファイルに、READMEの例に沿って`command`を`node`、`args`を`["./mcp/spritemcp-server.mjs"]`としてサーバーを登録する。`render_spritesheet`に`archetype`と出力先`outDir`を渡し、必要に応じて`palette`と`outline`を指定する。

## 変更履歴

- 2026-12-30: 初回登録
