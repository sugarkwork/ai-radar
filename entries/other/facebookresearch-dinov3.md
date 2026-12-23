---
name: "DINOv3"
genre: "other"
url: "https://github.com/facebookresearch/dinov3"
repo: "facebookresearch/dinov3"
license: "unknown"
stars: 11965
language: "Jupyter Notebook"
created: "2025-08-07"
updated: "2026-11-02"
forks: 1030
open_issues: 190
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12369
archived: false
flags: ["unverified"]
risk_notes: "unverified：実用性・再現性は未確認。READMEは重みへのアクセス承認を案内。添付範囲ではライセンス条件とOS要件を確認できず。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134006534317162981"]
fetched_at: "2026-12-23T12:57:06.022020+00:00"
---

# DINOv3

## 出来ること

- 画像から密な特徴量を抽出する視覚モデル群。公式READMEでは意味セグメンテーションと単眼深度推定の線形プローブ用コードも公開されている。画面操作エージェントへの直接統合は添付READMEで確認できない。

## 目的・背景

- 画像の局所的な特徴を下流の視覚タスクに利用するための参照実装。Web画像と衛星画像で事前学習したモデルが掲載されている。性能は著者の説明に基づく。

## 依存関係

- モデル読み込みにはPyTorchが必要。READMEはCUDA対応のPyTorchを強く推奨する。

## 実行条件

- 重みの取得には公式申請先での承認が必要。ローカルのリポジトリと重み、または承認後に通知される重みURLを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PyTorch公式手順に従ってインストールする。2. 公式のDINOv3重み申請先でアクセスを申請する。3. 承認メールのURLからwgetで重みを取得するか、URLを直接指定する。4. ローカルのリポジトリを指定し、READMEの例に従いtorch.hub.load()のweightsまたはbackbone_weightsに重みを渡す。添付READMEはコード例の途中で終了しているため、モデル名を含む完全な呼び出しは確認できない。

## 変更履歴

- 2026-12-23: 初回登録
