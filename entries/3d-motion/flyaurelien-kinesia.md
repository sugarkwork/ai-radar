---
name: "Kinesia"
genre: "3d-motion"
url: "https://github.com/flyaurelien/kinesia"
repo: "flyaurelien/kinesia"
flags: ["unverified"]
risk_notes: "添付READMEの範囲では、実行環境・依存関係・最短の導入手順を確認できないため記載していない。ベンチマーク値やデモの説明はリポジトリ作者による報告であり、独立した実測として扱っていない。"
stars: 52
forks: 10
open_issues: 0
size_kb: 76874
language: "Python"
created: "2026-10-08"
updated: "2026-12-20"
archived: false
license: "CC0-1.0"
commits_30d: 44
commits_90d: 44
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tokufxug/status/2132650336154488909"]
fetched_at: "2026-12-26T11:43:01.980363+00:00"
---

# Kinesia

## 出来ること

- READMEの説明によると、単眼動画から複数人の3D人体姿勢・メッシュを推定し、人物の追跡と再識別を行い、Blenderでアバターへモーションをリターゲットする。READMEには、複数人を共通の床面上に再構成する手法も記載されている。

## 目的・背景

- READMEは、画像ごとの推定結果を動画にそのまま適用すると、人体の揺れ、足滑り、人物ごとの奥行きの不一致、交差時のID切り替わりが生じる課題を挙げている。Kinesiaは、動画全体での人物ID維持、共通床面上の配置、足接地と重力を考慮した軌跡推定を目的として説明されている。READMEによれば、モデルの学習・微調整は行わない。

## 依存関係

- 添付READMEの範囲では、導入に必要な依存関係を確認できない。

## 実行条件

- READMEにはApple M4 Maxで処理した15秒・4人のデモ例が記載されている。これは作者が示すデモ条件であり、必要な実行環境や最小要件は添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの範囲では、インストールや実行の具体的なコマンドを確認できない。READMEはBlenderへのモーションリターゲット機能を説明しているが、詳細手順はここに含まれていない。

## 変更履歴

- 2026-12-26: 初回登録
