---
name: "Snappy & Harambot"
genre: "3d-motion"
url: "https://github.com/visnia-ai/snappy-and-harambot"
repo: "visnia-ai/snappy-and-harambot"
license: "MIT"
stars: 193
language: "Python"
created: "2026-12-17"
updated: "2026-12-28"
forks: 16
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 88861
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順は独立実測していない。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138548667724579159"]
fetched_at: "2026-12-31T14:45:41.713084+00:00"
---

# Snappy & Harambot

## 出来ること

- Snappyは爪を振る・まばたきするカニ型、Harambotは歩行・ダンス・宙返りを行うサル型の3Dプリント向けロボット。READMEではRobot Studioを、ロボットの切替、組立の分解表示・断面表示、部品表、配線、設計チェック、学習実行、シミュレーション上での学習済みポリシー操作に使うローカルWebアプリとして説明している。

## 目的・背景

- 家庭で3Dプリントして組み立てられる小型ロボットと、設計・組立・配線・シミュレーションを確認するための資料およびツールを提供するプロジェクト。

## 依存関係

- READMEの抜粋では個別依存パッケージの一覧を確認できない。Harambot v1.1はRaspberry Pi 3 A+を頭部に搭載し、19個のFeetech HD-1910サーボを使用すると記載。

## 実行条件

- Robot Studioの起動例として `.venv/bin/python -m studio` を記載。READMEはiOSアプリによるロボット遠隔操作にも言及する。環境構築の詳細条件はこのREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをコーディングエージェントで開き、READMEが案内する手順に従って環境を設定し、ロボットを1台選んで初期ビルドする。Robot Studioは `.venv/bin/python -m studio` で起動する。

## 変更履歴

- 2026-12-31: 初回登録
