---
name: "Gated DeltaNet-2"
genre: "model-serving"
url: "https://github.com/NVlabs/GatedDeltaNet-2"
repo: "NVlabs/GatedDeltaNet-2"
license: "unknown"
stars: 392
language: "Python"
created: "2026-05-08"
updated: "2026-10-11"
forks: 34
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 899
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・比較結果は作者側の報告で、独立実測として確認していない。実行環境、依存パッケージ、対応OSはREADMEに記載がなく不明。GitHub APIのライセンス判定はunknownだが、READMEにはNVIDIA Source Code License-NCと記載されている。詳細な利用条件はLICENSE本文で確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/NVIDIAAI/status/2130062717402898628"]
fetched_at: "2027-01-02T11:41:32.224739+00:00"
---

# Gated DeltaNet-2

## 出来ること

- 線形注意機構の再帰状態について、消去ゲートと書き込みゲートをチャネル単位で分離し、チャネル単位の減衰と組み合わせるGated DeltaNet-2のPyTorch実装。READMEにはFineWeb-Eduでの学習コマンドと実験結果が掲載されている。

## 目的・背景

- READMEの説明では、固定サイズの再帰状態に圧縮された記憶を更新する際、消去と書き込みは状態の異なる軸に作用するため、単一のスカラーゲートで両者を連動させずに制御する設計としている。

## 依存関係

- READMEはPyTorch実装とTritonに融合した学習処理に言及している。必要なパッケージとバージョンはREADMEに記載がなく不明。

## 実行条件

- READMEにはFineWeb-Eduの学習データディレクトリ等を引数に渡す学習コマンドがある。OS、GPU要件、必要なメモリ、対応環境の詳細は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 学習データ、検証データ、保存先、実験名、モデル名、設定ファイル、評価反復数、学習率、マイクロバッチサイズを指定し、README掲載の `python ../pretrain.py` コマンドを実行する。READMEは対話デバッグ用に `--interactive_job --debug` の追加も案内している。

## 変更履歴

- 2027-01-02: 初回登録
