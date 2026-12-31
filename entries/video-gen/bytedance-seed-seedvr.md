---
name: "SeedVR / SeedVR2"
genre: "video-gen"
url: "https://github.com/ByteDance-Seed/SeedVR"
repo: "ByteDance-Seed/SeedVR"
license: "Apache-2.0"
stars: 1525
language: "Python"
created: "2025-06-10"
updated: "2026-01-27"
forks: 99
open_issues: 52
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2488
archived: false
flags: ["unverified"]
risk_notes: "投稿の「ゲーム映像を実写同然にする」という効果はREADMEで確認できない。公式READMEは、重い劣化や大きな動きで不安定になる場合、軽い劣化の映像では過剰にディテールを生成して過度にシャープになる場合があると記載している。実用結果の独立検証は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/RealMarvelX/status/2125836109984707037"]
fetched_at: "2026-12-31T01:22:17.408878+00:00"
---

# SeedVR / SeedVR2

## 出来ること

- 動画復元を行うSeedVRと、1ステップの動画復元を掲げるSeedVR2を提供する。公式READMEは任意解像度への復元や高解像度動画への対応を説明しているが、重い劣化や大きな動きでは不安定な場合があり、劣化の軽い映像ではディテールを過剰生成することがあると記載している。

## 目的・背景

- 公式READMEによると、SeedVRは従来の復元モデルにおける生成能力や固定解像度、パッチ処理の推論速度に関する課題を扱う研究プロジェクト。SeedVR2は高解像度の動画復元を1ステップで行う手法として説明されている。

## 依存関係

- READMEのQuick StartではPython 3.10、requirements.txt、flash_attn==2.5.9.post1、NVIDIA Apexのインストールを案内している。

## 実行条件

- README掲載の基本手順はGitでリポジトリを取得し、conda環境を作成して依存関係をインストールする。実行にはREADMEが案内する追加依存のApexも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、公式リポジトリをcloneしてSeedVRディレクトリに移動し、Python 3.10のconda環境を作成・有効化する。requirements.txtと指定バージョンのflash_attnをインストールし、Apexを導入する。

## 変更履歴

- 2026-12-31: 初回登録
