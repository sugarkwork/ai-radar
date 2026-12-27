---
name: "CXP Character Forge"
genre: "3d-motion"
url: "https://github.com/CXP-2024/cxp-character-forge"
repo: "CXP-2024/cxp-character-forge"
license: "unknown"
stars: 137
language: "Python"
created: "2026-10-23"
updated: "2026-11-06"
forks: 9
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 15
size_kb: 538
archived: false
flags: ["unverified"]
risk_notes: "Tripo互換プロキシ、Blender 5.2、Houdini等の実行条件が記載されている。プロキシは公式Tripo /v3へ直接接続できず、任意の互換プロキシとの動作も保証されない。作者は手順が実プロジェクト由来と説明しているが、ここでは手順・成果を独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:17:24.644423+00:00"
---

# CXP Character Forge

## 出来ること

- READMEによると、Claude Code / Codex向けに、キャラクター設定画からTripoでのモデル生成、モデル分割、リギングと骨格検査、コンポーネント別の再テクスチャ、表情、衣服・髪の物理、MMD動作適用、レンダリングまでの手順をまとめている。各段階に方法、受け入れ基準、制作時の問題と対処がある。作者は一連の工程でMMDダンス動画を制作した例を提示しているが、成果は独立検証していない。

## 目的・背景

- AIプログラミングエージェントを使ったMMDキャラクター制作の工程と制作知見を、段階ごとの参照資料として提供する。READMEは、本リポジトリを一括自動生成器ではなく、各工程で人が結果を確認するskillと説明している。

## 依存関係

- README記載: Python 3.10以上とGit。モデル生成・再テクスチャにはTripo互換プロキシと利用者自身のキー、分割・リギング・表情・MMD動作・レンダリングにはBlender 5.2とmmd_tools、Charakuruの実行にはNode.js 22以上とVRM Add-on、衣服・髪のVellum計算にはHoudiniが必要。プロキシは /v1 と {code: "ok", data: ...} 形式を想定し、公式 /v3 へ直接接続できず、任意のプロキシとの互換性は保証されない。

## 実行条件

- README記載の導入方法は、リポジトリをClaude CodeまたはCodexのskillsディレクトリへcloneし、python scripts/bootstrap.pyを実行する。Tripoプロキシ設定はproxy-config.example.jsonを複製して設定するか、TRIPO_PROXY_BASE_URLおよびTRIPO_PROXY_KEY_FILE環境変数を使う。READMEは、実際の生成タスクがサービス枠を消費し、費用はサービス提供者によると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例: `git clone https://github.com/CXP-2024/cxp-character-forge.git ~/.codex/skills/cxp-character-forge`、`cd ~/.codex/skills/cxp-character-forge`、`python scripts/bootstrap.py`。利用時はエージェントにキャラクター制作を依頼するか、Codexで`$cxp-character-forge`を明示して呼び出す。工程別の方法はREADMEが案内するreferences文書を参照する。

## 変更履歴

- 2026-12-27: 初回登録
