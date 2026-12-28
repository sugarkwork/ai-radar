---
name: "Microduck"
genre: "other"
url: "https://github.com/pollen-robotics/microduck"
repo: "pollen-robotics/microduck"
license: "Apache-2.0"
stars: 14749
language: "Rust"
created: "2026-07-29"
updated: "2026-12-27"
forks: 1920
open_issues: 122
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 43501
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130619969398608131"]
fetched_at: "2026-12-28T14:39:47.396540+00:00"
---

# Microduck

## 出来ること

- 公式READMEによると、Microduckは強化学習ポリシーで動く小型二足ロボットの制御ソフトウェア。ゲームパッドで歩行操作し、車輪を付けてローラーモードに切り替え、くちばしで物を拾い、倒れた状態から自力で起き上がる。座る、ボールを蹴る、前転、鳴き声の再生にも対応するとREADMEは説明している。

## 目的・背景

- リポジトリは「ロボットの脳」にあたるソフトウェアを提供する。READMEは、約25 cm・800 gの機体をRockchip RK3566上で動かし、15個のサーボをニューラルネットワークのポリシーで制御する構成を記載。ポリシーの学習、MuJoCo、PPO、sim2real手順、ONNX出力は別リポジトリmicroduck_rlで扱うと案内している。

## 依存関係

- READMEに明記された構成要素はRust、MuJoCo・PPOによる別リポジトリでのポリシー学習、および本リポジトリが読み込むONNXポリシー。詳細な依存パッケージ一覧はREADME本文にない。

## 実行条件

- README記載の実機構成はRockchip RK3566搭載のMicroduckロボット。50 Hz制御ループと15個のサーボを含む。開発ボードのセットアップ手順やシミュレーションの案内はREADMEからリンクされているが、この入力のREADME本文だけでは具体的なOS・バージョン・必要な周辺機器の全条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、実機利用者向けの入口としてrobotctlのコマンド、ゲームパッド設定、NFCタグ、更新方法をまとめたCheat sheetを案内している。開発者向けには開発ボードのセットアップ資料とシミュレーション資料を案内している。詳しい操作手順はリンク先資料を参照。

## 変更履歴

- 2026-12-28: 初回登録
