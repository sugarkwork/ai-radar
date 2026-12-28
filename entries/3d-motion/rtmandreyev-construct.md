---
name: "Construct"
genre: "3d-motion"
url: "https://github.com/rtmandreyev/construct"
flags: ["unverified"]
risk_notes: "寸法や組立関係の正確さ、再構築結果、Blenderでの実用性は独立に検証していない。READMEに記された機能・効果は作者の説明。"
repo: "rtmandreyev/construct"
stars: 230
forks: 22
open_issues: 1
size_kb: 629007
language: "Python"
created: "2026-10-24"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130459985901404422"]
fetched_at: "2026-12-28T21:36:21.346443+00:00"
---

# Construct

## 出来ること

- 部品名、実寸、部品同士の接続や動きを含む構造記述から、名前付き部品と可動接続を持つ3Dモデルを構築する。部品データを変更して再構築でき、READMEはBlenderへの出力にも触れている。

## 目的・背景

- 物体について調べた情報を、部品・寸法・接続関係と、それぞれが測定済みか推定かを含む構造化記述にまとめ、再利用可能なモデルとして扱うことを目指す。寸法の正確さや推定の妥当性は独立確認していない。

## 依存関係

- READMEによるとConstruct自体はPython標準ライブラリとブラウザーのみを必要とし、Construct内にAPIキーやネットワークサービスは不要。エージェント連携先やモデルの追加条件はこのREADMEの記述範囲では特定できない。

## 実行条件

- READMEはPython標準ライブラリとブラウザーで利用できると説明している。対応OSや必要なPythonのバージョンはREADMEの提示部分に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿った流れは、対象物について調べ、部品・寸法・位置・接続関係を構造記述にまとめ、Constructで検査・構築し、必要なら部品データを変更して再構築すること。Hermesでは `hermes plugins install rtmandreyev/construct#hermes/construct` と記載されている。

## 変更履歴

- 2026-12-28: 初回登録
