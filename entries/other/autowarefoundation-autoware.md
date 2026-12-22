---
name: "Autoware"
genre: "other"
url: "https://github.com/autowarefoundation/autoware"
flags: ["unverified"]
risk_notes: "具体的なOS・ハードウェア要件と依存パッケージの版は添付READMEでは確認できない。性能や実用性は独立検証していない。"
repo: "autowarefoundation/autoware"
stars: 12330
forks: 3757
open_issues: 82
size_kb: 2523
language: "Dockerfile"
created: "2015-08-24"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 25
commits_90d: 63
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:02:38.060253+00:00"
---

# Autoware

## 出来ること

- READMEによると、センサー融合、信号認識、物体追跡、自己位置推定、経路計画、車両制御を扱う。AWSIMによるデジタルツイン、rosbag再生、シナリオシミュレーションも案内されている。

## 目的・背景

- 自動運転の認識から制御までを扱うオープンソースのソフトウェア基盤。READMEはロボタクシー、配送車両、バスなどを適用例として挙げる。

## 依存関係

- READMEにはDockerによる導入とrosbag再生、AWSIMを使うシミュレーションの記載がある。必須依存関係の一覧やバージョンは不明。

## 実行条件

- ソースまたはDockerからのセットアップを案内。対象OSや必要な計算資源の詳細は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- [公式インストール案内](https://docs.autoware.org/main/installation/)からソースまたはDockerの手順を選ぶ。シミュレーションは[公式ガイド](https://docs.autoware.org/main/simulation/)へ進む。リンク先の手順本文は今回未取得。

## 変更履歴

- 2026-12-22: 初回登録
