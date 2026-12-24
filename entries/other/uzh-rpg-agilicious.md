---
name: "Agilicious"
genre: "other"
url: "https://github.com/uzh-rpg/agilicious"
repo: "uzh-rpg/agilicious"
license: "unknown"
stars: 688
language: "TeX"
created: "2022-06-14"
updated: "2023-03-07"
forks: 76
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3943
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、公式ライセンスは学術利用向けライセンス契約書で、共同研究等でのアクセス申請先が案内されている。利用条件の詳細は契約書で確認が必要。GitHub API上のライセンス識別値はunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136164438495445090"]
fetched_at: "2026-12-24T20:50:14.589981+00:00"
---

# Agilicious

## 出来ること

- クアッドローターのアジャイル飛行向けに、制御器、推定器、参照軌道、サンプラー、ブリッジ、パイロット、セーフティガード、シミュレーターを備える。MPC、増分型非線形動的反転、幾何制御、カスケードPIDの各制御器や、EKF、RotorSインターフェース、BetaFlightコントローラー向けシリアルブリッジなどをREADMEに列挙している。READMEでは、シミュレーターは設定可能で、実時間より大幅に速く実行できると説明している（独立実測ではない）。

## 目的・背景

- University of ZurichのRobotics and Perception Groupが開発・使用している、自律的でアジャイルなクアッドローター飛行のためのハードウェア・ソフトウェア枠組み。READMEは、モデルベースおよびニューラルネットワークベースの制御器をサポートすると説明している。

## 依存関係

- READMEによると、agilibは依存関係を最小限にしており、主な依存先としてEigenを挙げている。agirosは一般的なROSインターフェースへのバインディングを提供する。個別環境での依存バージョンはREADME記載の範囲では不明。

## 実行条件

- READMEはagirosを通じてシミュレーションと実機でのセットアップを支援すると説明している。OS、対応ROS版、具体的なハードウェア要件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEには具体的なインストール・起動手順がない。README掲載のドキュメント入口からセットアップ手順を確認する。

## 変更履歴

- 2026-12-24: 初回登録
