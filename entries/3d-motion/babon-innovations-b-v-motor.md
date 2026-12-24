---
name: "MOTOR"
genre: "3d-motion"
url: "https://github.com/Babon-Innovations-b-v/motor"
repo: "Babon-Innovations-b-v/motor"
license: "MIT"
stars: 22
language: "Python"
created: "2026-11-08"
updated: "2026-12-22"
forks: 4
open_issues: 23
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 78870
archived: false
flags: ["unverified"]
risk_notes: "README掲載の精度・実行時間はリポジトリ作者が報告した評価値で、独立実測ではない。READMEは検証を進行中と説明し、掲載デモと論文の試験は旧モデルによるものとしている。身体モデルはコードと別のライセンス条件を持つ。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tokufxug/status/2135907397655023998"]
fetched_at: "2026-12-24T17:21:06.778729+00:00"
---

# MOTOR

## 出来ること

- SOMA形式の身体データをMyoFullBody筋骨格モデルに合わせ、関節角度・関節モーメント・床反力・筋活性と筋張力を出力する。READMEでは、全記録をまとめて解くwhole-trial solveも任意機能として説明されている。残差力は計測・記録するが適用せず、時間方向に前進シミュレーションする方式ではない。

## 目的・背景

- 物理AIモデルが推定または生成した身体を、全身筋骨格モデルに対応づけて力学量を求めるGPUソルバーとして説明されている。OpenCap LabValidation公開データで検証を進めているとREADMEに記載。

## 依存関係

- README記載の固定バージョンはNewton 1.7.0、MuJoCoおよびMuJoCo Warp 3.15.0、Warp 1.18.0。Python依存関係はuv.lockに固定されている。

## 実行条件

- Python 3.12。CUDA GPUがない場合はMuJoCo CPUバックエンドでフレームごとに処理し、GPU向けチェックは省略される。入力はjob.jsonと、身体ごとのSOMA形式データを含む.npz。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は `uv sync --frozen` で環境を同期し、`.venv/bin/python -m motor.run job.json out.json` を実行する。公開データ例は `.venv/bin/python -m examples.soma_template /tmp/motor-example --frames 30 --kg 70`。

## 変更履歴

- 2026-12-24: 初回登録
