---
name: "EvoEngine"
genre: "model-serving"
url: "https://github.com/infinigence/EvoInf-EvoEngine"
repo: "infinigence/EvoInf-EvoEngine"
stars: 33
forks: 5
open_issues: 7
size_kb: 11127
language: "Python"
created: "2026-11-28"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134124076230955437"]
fetched_at: "2026-12-22T14:46:21.696244+00:00"
---

# EvoEngine

## 出来ること

- 単一モデル・デバイス・ワークロードを隔離し、コーディングエージェントによる推論経路の最適化を支援する。固定参照との正しさの比較と独立したペア計測で変更を評価し、検証済みの変更を単独エンジンや上流へのPRとして提供できる。

## 目的・背景

- 複数バックエンドを持つ推論基盤から対象を切り出し、forward pass、KV/state経路、生成ループを調査しやすくする。READMEでは実験結果と本番向け移植を区別している。

## 依存関係

- Python 3.11以上。バックエンドごとに依存関係を分離する設計。個別ターゲットの依存パッケージは取得範囲では不明。

## 実行条件

- READMEの認定対象にはNVIDIA SM100、Apple silicon、Jetsonが含まれる。対象モデルに対応するデバイスと実験設定が必要。PythonパッケージとCLIの名称は enginetailor。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ワークロード、正しさの検査、性能閾値、予算を設定する。Managerがプロファイルを取り、ボトルネックをWorkerへ割り当てる。Verifierが正しさを確認して再計測する。マージ後に再度検査し、検証済み経路を単独エンジンとして提供するか、上流PRへ移植する。

## 変更履歴

- 2026-12-22: 初回登録
