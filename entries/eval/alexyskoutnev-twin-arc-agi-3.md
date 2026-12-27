---
name: "TWIN: Playing an Unknown Game with a Test-Time Digital Twin"
genre: "eval"
url: "https://github.com/Alexyskoutnev/TWIN-ARC-AGI-3"
repo: "Alexyskoutnev/TWIN-ARC-AGI-3"
license: "MIT"
stars: 11
language: "Python"
created: "2026-07-31"
updated: "2026-12-09"
forks: 0
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 13398
archived: false
flags: ["unverified"]
risk_notes: "README記載のスコア・比較結果は作者側の報告で、独立した再実行による確認はしていない。READMEで確認できた範囲に実行手順、依存関係、対応OSの詳細はない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maxdkhye/status/2131998882120798502"]
fetched_at: "2026-12-27T03:48:08.708055+00:00"
---

# TWIN: Playing an Unknown Game with a Test-Time Digital Twin

## 出来ること

- 未知のARC-AGI-3ゲームを観察し、状態遷移 `step(grid, action) -> grid` とゴール判定 `goal_reached(grid) -> bool` をPythonコードのワールドモデルとして記述する。過去の操作をモデル上で再生して整合性を確認し、モデル内で解を探索してから実ゲームで操作する。予測と実際が食い違うと実行を止め、コードを修正する方式とREADMEは説明している。

## 目的・背景

- ゲームのルールを実行可能なモデルにして、実ゲーム上の操作を行う前にモデル内で計画を試す研究プロジェクト。READMEの作者報告では、公開ARC-AGI-3の25ゲームで23ゲームをクリアし、183レベル中179レベルをクリア、スコアは93.3/100。スコアはベンチマークの操作効率指標で、全25ゲーム・183レベルを各1回実行し、パラメータ探索なしと説明されている。これらの結果はREADME記載の報告であり、独立実測ではない。

## 依存関係

- READMEで確認できた範囲では、具体的な依存パッケージの一覧は不明。

## 実行条件

- READMEで確認できた範囲では、必要なOS、実行環境、APIキー等の条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは処理の流れとして、(1) ゲーム状態を観察する、(2) `model.py` に遷移とゴール判定を記述する、(3) 記録済み操作をモデル上で再生して一致を確認する、(4) モデル内でゴールまでの経路を探索する、(5) 経路を実ゲームで一手ずつ実行し、不一致があれば停止してモデルを修正する、と説明している。リポジトリの具体的なセットアップ・起動コマンドは、提供されたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
