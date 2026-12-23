---
name: "AniDoc"
genre: "image-gen"
url: "https://github.com/robbyant-research/AniDoc"
flags: ["unverified"]
risk_notes: "READMEのclone先はyihao-meng/AniDocで、対象URLと異なる。依存パッケージの詳細は添付READMEに記載がない。学習コードは未公開とされる。"
repo: "robbyant-research/AniDoc"
stars: 596
forks: 48
open_issues: 5
size_kb: 32395
language: "Python"
created: "2024-12-18"
updated: "2025-04-15"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135675028217938007"]
fetched_at: "2026-12-23T10:22:51.809495+00:00"
---

# AniDoc

## 出来ること

- キャラクター設計画像を参照して線画の連続フレームを着色する。作者はポーズや縮尺が異なる場合の着色も説明している。

## 目的・背景

- アニメーション制作における線画の着色とキャラクター外観の一貫性を支援する研究プロジェクト。

## 依存関係

- Conda、Python 3.8、Stable Video Diffusion、AniDocのUnet・ControlNet、CoTrackerのチェックポイントを使用する。

## 実行条件

- 作者はLinuxで検証し、推論時のVRAM使用量を約14GBと報告。標準入力は14フレーム。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いConda環境を作成し、install.shを実行する。指定の重みを配置し、scripts_infer/anidoc_inference.shの入力を設定して実行する。独自動画はprocess_video_to_14frame.pyで14フレームに変換する。

## 変更履歴

- 2026-12-23: 初回登録
