---
name: "Gaussian Grouping"
genre: "3d-motion"
url: "https://github.com/lkeab/gaussian-grouping"
repo: "lkeab/gaussian-grouping"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "添付READMEには詳細なインストール手順、依存パッケージ、実行環境の条件がない。個別環境での動作や、README記載の品質・速度に関する効果は独立に確認していない。"
stars: 1084
forks: 76
open_issues: 67
size_kb: 40964
language: "Jupyter Notebook"
created: "2023-11-28"
updated: "2024-07-04"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134249892675539168"]
fetched_at: "2026-12-21T22:52:59.169539+00:00"
---

# Gaussian Grouping

## 出来ること

- 3D Gaussian Splattingのシーンを再構成しながら、物体インスタンスや背景領域をグループ化し、選択したグループの物体除去、インペインティング、色付け、シーン再構成などを行う手法。これらの機能と効果はREADMEに記載された作者側の説明で、個別環境での動作や結果は独立に確認していない。

## 目的・背景

- 通常のGaussian Splattingは外観と形状の再現に重点があり、細かな物体単位の理解が不足するという課題に対し、各GaussianにコンパクトなIdentity Encodingを追加してグループ化する。READMEでは、SAMによる2Dマスク予測を微分可能レンダリング中の教師信号として使い、3D空間的一貫性の正則化を加えると説明している。

## 依存関係

- READMEは手法の説明でSAMの2Dマスクを利用するとしている。具体的なパッケージや依存バージョンは添付READMEに記載がない。

## 実行条件

- READMEはインストール文書と学習・レンダリング文書を案内しているが、それらの内容は添付されていないため、OS、ハードウェア、Python環境などの条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、まず `docs/install.md` のインストール手順を参照し、次に `docs/train.md` で自分のシーンを学習する。学習後の物体除去・インペインティングは `docs/edit_removal_inpaint.md` を参照する。各文書の詳細手順は今回の資料には含まれていない。

## 変更履歴

- 2026-12-22: 初回登録
