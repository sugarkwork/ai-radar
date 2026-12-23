---
name: "USDCraft"
genre: "3d-motion"
url: "https://github.com/NVlabs/USDCraft"
repo: "NVlabs/USDCraft"
stars: 369
forks: 32
open_issues: 7
size_kb: 109831
language: "Python"
created: "2026-10-20"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/CY160909/status/2122947236095033441"]
fetched_at: "2026-12-23T22:04:05.214755+00:00"
---

# USDCraft

## 出来ること

- READMEによると、テキスト、参考画像、またはメッシュと写真から3D資産を生成・再構築し、URDF・USD・USDZに出力する。v2は布、柔軟体、ケーブル、液体などを扱い、PhysXによるアクションテストとビューアーを提供する。

## 目的・背景

- シミュレーション向け資産をPythonプログラムとして構築するエージェント型フレームワーク。READMEはレンダリングと幾何計測による確認を説明している。元投稿のUSDCraft-10KはREADMEに別途データセットとしてリンクされている。

## 依存関係

- Python 3.12、uv、Node.js（^20.19 または >=22.12）、npm。セットアップでPlaywright用Chromiumを導入する。API方式ではOpenAI API互換の接続先を設定できる。

## 実行条件

- READMEの前提OSはmacOSまたはLinux。API方式では.envにOPENAI_API_KEYを設定する。Codex経由の方式はREADMEによると別途APIキー不要。Windowsの対応は記載されていない。外部取得物には別の利用条件・ライセンスが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリルートで `uv sync`、`uv run usdcraft setup` を実行する。API方式では `.env.example` を `.env` にコピーし、OPENAI_API_KEYを設定する。生成例は `uv run usdcraft generation "a cotton tote bag with two shoulder straps"`。再構築例は `uv run usdcraft reconstruction assets/reconstruction/egg_carton/mesh.glb --image assets/reconstruction/egg_carton/photo.jpg`。

## 変更履歴

- 2026-12-23: 初回登録
