---
name: "WorldFoundry"
genre: "video-gen"
url: "https://github.com/OpenEnvision/WorldFoundry"
repo: "OpenEnvision/WorldFoundry"
stars: 378
forks: 34
open_issues: 0
size_kb: 358490
language: "Python"
created: "2026-07-09"
updated: "2026-11-25"
archived: false
license: "Apache-2.0"
commits_30d: 9
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120352320353443903"]
fetched_at: "2026-12-01T05:40:41.679482+00:00"
---

# WorldFoundry

## 出来ること

- READMEによると、270以上のワールドモデルを共通のCLI、Python API、ブラウザー環境から利用し、生成結果を統合ベンチマークで評価できる。対象として動画生成、インタラクティブワールド、3D/4D再構成、視覚・言語・行動（VLA）ポリシーを挙げている。モデルやベンチマークのカタログ確認、推論の実行、出力の評価、MCP経由のエージェント利用にも対応する。

## 目的・背景

- モデル、ベンチマーク、チェックポイント、実行準備状況を一つのカタログとワークフローで扱い、推論と評価の入口を統一するための基盤。READMEでは、利用面が同じカタログとパイプラインを使うと説明している。

## 依存関係

- README記載のシステム要件はLinuxとNVIDIA CUDA対応GPU。既定の統合環境ではCUDA 12.8以降に対応するドライバーが必要。GitとConda、またはNVIDIA Container Toolkitを備えたDockerを使う。モデルによって専用環境、GPUアーキテクチャ、VRAM要件が異なる。

## 実行条件

- CPUのみの環境でもカタログ閲覧、ヘルプ表示、モデル状態確認、設定表示、実行計画のみの確認はできるが、重みを読み込むモデル実行にはREADME記載のGPU等の条件がある。チェックポイントやデータなどはリポジトリに含めず、Hugging Faceキャッシュまたは指定のデータ領域に置く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、`GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/OpenEnvision/WorldFoundry.git` で取得してディレクトリに移動し、`bash scripts/setup/bootstrap_worldfoundry.sh` を実行する。その後、新しいシェルごとに `source tmp/worldfoundry_unified_env.sh` と `conda activate "${WORLDFOUNDRY_UNIFIED_ENV_PREFIX}"` を実行し、`wf --help` でCLIを確認する。

## 変更履歴

- 2026-12-04: 初回登録
