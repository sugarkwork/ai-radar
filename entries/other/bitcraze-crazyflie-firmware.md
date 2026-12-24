---
name: "Crazyflie Firmware"
genre: "other"
url: "https://github.com/bitcraze/crazyflie-firmware"
repo: "bitcraze/crazyflie-firmware"
license: "GPL-3.0"
stars: 1612
language: "C"
created: "2014-02-21"
updated: "2026-12-23"
forks: 1331
open_issues: 90
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 99305
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス測定値はGPL-3.0だが、READMEはコードをLGPL-3.0としている。ライセンス表記が食い違う。 ライセンス表記に食い違いがあります。GitHub APIの測定値はGPL-3.0、READMEはLGPL-3.0と記載しています。適用ライセンスは確定できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136164438495445090"]
fetched_at: "2026-12-24T20:47:45.981707+00:00"
---

# Crazyflie Firmware

## 出来ること

- Crazyflie 2.xおよびRoadrunner向けファームウェアのソースコードを提供する。READMEはビルドと書き込みの手順、公式ドキュメント、APIドキュメント生成方法を案内している。

## 目的・背景

- Crazyflieシリーズのプラットフォームで使用するファームウェアを開発・変更するためのリポジトリ。Crazyflie 1.0は2017.06リリースが最後の対応版で、READMEは同機種で変更する場合に2017.06タグからブランチを作るよう案内している。

## 依存関係

- READMEにファームウェアの依存関係の一覧はない。APIドキュメント生成にはtoolbeltを使い、`tb build-docs`で生成、`tb docs`で閲覧すると記載されている。

## 実行条件

- READMEで明記されている対象はCrazyflie 2.xとRoadrunner。Crazyflie 1.0は2017.06リリースまで。ビルド環境や必要なツールの詳細はREADMEからリンクされたビルド・書き込み手順を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Building and Flashing」からビルド・書き込み手順を参照する。APIドキュメントを生成する場合はtoolbeltを用いて`tb build-docs`を実行し、`tb docs`で閲覧する。

## 変更履歴

- 2026-12-24: 初回登録
