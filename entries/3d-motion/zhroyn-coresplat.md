---
name: "CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting"
genre: "3d-motion"
url: "https://github.com/Zhroyn/coresplat"
flags: ["unverified"]
risk_notes: "READMEではデモと重みは公開待ちです。実行手順、依存関係、実行条件はREADMEに記載がなく、現時点での再現方法は確認できません。"
repo: "Zhroyn/coresplat"
stars: 24
forks: 0
open_issues: 1
size_kb: 2612
language: "unknown"
created: "2026-12-08"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131833970161832219"]
fetched_at: "2026-12-27T07:40:56.173762+00:00"
---

# CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting

## 出来ること

- 少数の入力写真から、単一のforward passでシーンを3D Gaussianとして再構成する手法を紹介しています。READMEは初回公開について「the method and its reconstruction results」と説明しています。デモと重みは公開待ちです。

## 目的・背景

- 固定数のqueryを使う場合、初期位置によってシーン内の再構成容量の配分が決まります。READMEの説明では、Angular Coverage Samplingが深度推定を3Dへ逆投影し、既存scaffoldがカバーする視線方向の隙間を埋めるscaffold点を選びます。

## 依存関係

- READMEに依存関係の記載はありません。

## 実行条件

- READMEに実行条件の記載はありません。デモと重みはREADME上で公開待ちです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに実行手順はありません。手法の概要として、Angular Coverage Samplingでscaffold点を選び、geometry queryで局所scaffold間隔に応じてGaussian中心を移動し、その更新位置を使うappearance queryで画像情報から色とopacityを予測すると説明されています。両段階で、3D位置を介したquery間の関係付けと、カメラ局所のray方向を介した画像特徴との対応付けにScene–Ray Geometric Attentionを使います。これはREADMEに記載された手法説明であり、実行・再現を確認した結果ではありません。

## 変更履歴

- 2026-12-27: 初回登録
