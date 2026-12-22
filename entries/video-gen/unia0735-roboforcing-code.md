---
name: "RoboForcing"
genre: "video-gen"
url: "https://github.com/UNIA0735/roboforcing-code"
repo: "UNIA0735/roboforcing-code"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 12632
archived: false
flags: ["unverified"]
risk_notes: "実用性・再現性は未確認（unverified）。添付READMEは途中で切れており、インストール・推論コマンドや詳細な実行条件は確認できない。評価値は作者の報告。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134151742585540925"]
fetched_at: "2026-12-22T14:01:28.900453+00:00"
---

# RoboForcing

## 出来ること

- 開始画像と動作のキーポイント、カメラ幾何を条件として、ロボットや人の手の操作動画を逐次生成する推論コード。作者は4ステップの生成とローリングKVキャッシュを説明している。

## 目的・背景

- 異なるロボットのグリッパーと人の手を共通の42スロットの2Dキーポイントヒートマップで表現し、カメラ姿勢をPRoPEで注意層に反映する。作者によれば学習データは人とロボットの動画計7,227時間。評価結果はREADMEに掲載された作者の測定値。

## 依存関係

- READMEのバッジにPython 3.12、PyTorch 2.13を記載。公開済みとされる4ステップのチェックポイントはBF16で56.23 GB。その他の依存関係は添付範囲では不明。

## 実行条件

- 作者はモデル構成とストリーミング推論コードを公開したと記載。GPU、VRAM、OSの要件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallation、Inferenceへのリンクはあるが、添付範囲に手順本文は含まれていない。実行コマンドは確認できない。

## 変更履歴

- 2026-12-22: 初回登録
