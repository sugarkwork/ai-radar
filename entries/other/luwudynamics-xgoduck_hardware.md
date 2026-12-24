---
name: "XGO-Duck"
genre: "other"
url: "https://github.com/LuwuDynamics/xgoduck_hardware"
repo: "LuwuDynamics/xgoduck_hardware"
license: "unknown"
stars: 2265
language: "Game Maker Language"
created: "2026-09-24"
updated: "2026-12-22"
forks: 286
open_issues: 12
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 50
size_kb: 211753
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはAPIでunknownとされ、READMEからも利用条件を確認できない。3Dデータを含む各素材のライセンス・商用利用条件・帰属表示は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133985143836528779"]
fetched_at: "2026-12-24T06:25:32.387210+00:00"
---

# XGO-Duck

## 出来ること

- XGO-Duckのロボット構造を3Dプリントし、電子部品と組み合わせて組み立てるためのハードウェア資料を提供。READMEにはV5（音声・映像設計）とV2（従来設計）の3MFプロジェクト、個別STL、部品表、拡張基板資料への案内がある。

## 目的・背景

- READMEによると、XGO-DuckはPollen RoboticsのMicroduckをLuwu Dynamicsが改変した、Arduino UNO Qと15個のFeetech 1910サーボを使うプリント可能な二足歩行ロボット。構造を印刷し、電子部品を準備して組み立てるためのハードウェア起点のリポジトリとして説明されている。

## 依存関係

- 印刷プロジェクトを開くソフトとしてBambu StudioがREADMEに記載されている。電子構成はArduino UNO Q、Feetech 1910サーボ15個、Luwu UNO Q拡張基板、QMI8658A IMU。制御・学習には別のランタイムおよびRLリポジトリが案内されている。

## 実行条件

- README記載の印刷プロジェクトはV5またはV2の3MFをBambu Studioで開き、使用プリンターとPLA/TPUの割り当てを確認してからスライス・印刷する。保存プロファイルはP1P／0.4 mmノズル、各9プレート。これはスライス済みG-codeではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 用途に合わせてV5（音声・映像設計）またはV2（従来設計）の3MFを選ぶ。2. Bambu Studioで開き、プリンターとPLA/TPU割り当てを確認する。3. 必要な筐体バージョンを選び、スライスして印刷する。4. READMEから部品表と組み立てガイドを参照して組み立てる。

## 変更履歴

- 2026-12-24: 初回登録
