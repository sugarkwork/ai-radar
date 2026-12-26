---
name: "OpenPersonGS"
genre: "3d-motion"
url: "https://github.com/justianbuilds/OpenPersonGS"
repo: "justianbuilds/OpenPersonGS"
license: "MIT"
stars: 109
language: "Python"
created: "2026-12-24"
updated: "2026-12-25"
forks: 17
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 3335
archived: false
flags: ["unverified"]
risk_notes: "READMEの提供部分はQuickstartの途中で終わっており、具体的な導入・実行手順、依存関係、対応OSは確認できない。RTX 3090での検証結果や品質指標はリポジトリ作者の報告で、独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136914951969157520"]
fetched_at: "2026-12-26T22:34:21.104550+00:00"
---

# OpenPersonGS

## 出来ること

- READMEによると、1枚の画像から人物の3D Gaussian Splattingを作るワークフロー。画像チェック、ターンアラウンド生成、カメラ較正、形状確認、マルチビュー処理、部位ごとの修正、QA、オフラインWebGLビューア出力の8段階で構成される。

## 目的・背景

- 作者は、単一画像からの人物再構成で脚や手、髪などに形状の崩れが出る問題に対し、全体を一度に処理せず段階ごとに確認し、問題のある部位を個別に修正する方針を説明している。

## 依存関係

- 提供されたREADME部分では、依存パッケージの一覧を確認できない。

## 実行条件

- READMEは単一のコンシューマー向けGPUでの利用を掲げ、RTX 3090での検証を報告している。RTX 4090、RTX 5090、16GBカード向けのプリセットも掲載されているが、提供された部分から各環境での実行条件や検証状況を確定できるのはRTX 3090の作者報告のみ。OSや導入条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが示す工程は、入力画像のピクセル監査とSHA-256固定、固定カメラでのターンアラウンド生成、RGBAマットと開いた円弧のカメラ較正、形状確認と下半身の補正、マルチビュー処理、部位別修正、QAスイープ、オフラインWebGLビューア出力。具体的なインストール・起動コマンドは提供部分に含まれていない。

## 変更履歴

- 2026-12-26: 初回登録
