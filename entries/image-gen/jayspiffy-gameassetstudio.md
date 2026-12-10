---
name: "Game Asset Studio"
genre: "image-gen"
url: "https://github.com/JaySpiffy/GameAssetStudio"
repo: "JaySpiffy/GameAssetStudio"
license: "unknown"
stars: 287
language: "Python"
created: "2026-11-22"
updated: "2026-12-10"
forks: 38
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 25729
archived: false
flags: ["unverified"]
risk_notes: "機能・互換性・必要リソース・ライセンスに関する記載はREADME上の説明であり、実用性や再現性は独立確認していない。READMEの「MIT license」と測定値のlicense=unknownは一致しないため、ライセンス条件は要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/Shoumya23/status/2130861262167032044"]
fetched_at: "2026-12-10T16:24:45.760478+00:00"
---

# Game Asset Studio

## 出来ること

- READMEによると、ローカルGPUを使ったゲーム用アセット制作を掲げ、テキストや参照画像からのキャラクター画像生成、背景除去、スプライトアニメーション、タイルやUIの作成、画像編集・アップスケーリング、2Dライティング用マップ生成を扱う。Godot 4やUnityなどへの出力、Godot 4とのライブ同期、MCP経由での操作機能も説明されている。これらはREADMEに記載された機能で、独立に動作確認した結果ではない。

## 目的・背景

- READMEは、単なる画像生成にとどまらず、キャラクター・アニメーション・ワールド・UI・音声を含むゲームアセット制作工程をローカル環境で扱うツールとして紹介している。

## 依存関係

- READMEのQuickstartはDocker Composeによる起動と、Python 3標準ライブラリを使うと説明されたモデル取得スクリプトを案内している。ローカルでニューラル生成する場合はNVIDIA Container Toolkitも必要と記載。

## 実行条件

- READMEはローカルニューラル生成にWindows（WSL2 Docker Desktop）またはLinuxとNVIDIA GPUを挙げ、静止画生成・編集にはVRAM 12 GB以上、Wan 2.2 14Bアニメーションには16 GB以上を推奨している。macOSやAMD GPUなどではリモートComfyUIを利用する構成を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順：`git clone https://github.com/JaySpiffy/GameAssetStudio.git`、`cd GameAssetStudio`、`docker compose up -d --build`で標準構成を起動する。12 GB VRAM向けには`docker compose -f docker-compose.yml -f docker-compose.lite.yml up -d --build`を案内。続いて`python scripts/download_models.py --preset starter --in-docker`でStarterモデルを取得する。READMEはStarter Packを約37 GBと記載している。

## 変更履歴

- 2026-12-10: 初回登録
