---
name: "Pseudo Pixel"
genre: "3d-motion"
url: "https://github.com/craigrusselltiu/pseudo-pixel"
repo: "craigrusselltiu/pseudo-pixel"
license: "MIT"
stars: 10
language: "Python"
created: "2026-10-06"
updated: "2026-10-13"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 529
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132717290701439328"]
fetched_at: "2026-12-26T10:42:28.664373+00:00"
---

# Pseudo Pixel

## 出来ること

- 参照画像からキャラクター等の3Dモデルを生成し、リグ・着色・アニメーションを付けて、Blenderで8方向から小さくレンダリングしたスプライトシートを作るためのコーディングエージェント用プロジェクトです。READMEでは、各アニメーション・方向ごとにPNGシートとAseprite形式のJSONを出力すると説明しています。これらはREADMEに記載された作者の説明で、独立した動作確認は未確認です。

## 目的・背景

- キャラクター等の参照画像から、方向を変えてもシルエットや衣装の一貫性を保つスプライト素材を作る流れを提供します。生成形状、色、動きをプレビューして調整するチェックポイントがREADMEに記載されています。

## 依存関係

- Blender 5.2以降と、画像から3Dを生成するTripoSGのセットアップが必要です。README記載のTripoSG環境にはPyTorch、torchvision等のPythonパッケージが含まれます。

## 実行条件

- READMEのセットアップ例ではNVIDIA GPUが必要とされ、RTX 3060 12 GBでのテストと、初回利用時に約8 GBの重みをダウンロードする旨が記載されています。Linux/macOSではpipのパスを変更する説明があります。これらの環境条件や再現性は独立検証されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blender 5.2以降をインストールし、リポジトリを取得してTripoSG環境をセットアップします。対応するコーディングエージェントにリポジトリ内のskillを読み込ませ、参照画像と作りたい動作（例: idle、run、attack）を渡します。形状・色・動きのプレビューを確認して調整し、最後にスプライトシートをレンダリングします。

## 変更履歴

- 2026-12-26: 初回登録
