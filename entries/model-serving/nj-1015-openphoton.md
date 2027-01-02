---
name: "OpenPHOTON"
genre: "model-serving"
url: "https://github.com/nj-1015/OpenPHOTON"
repo: "nj-1015/OpenPHOTON"
license: "MIT"
stars: 5
language: "Python"
created: "2026-08-02"
updated: "2026-08-08"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 319
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとHugging Face上のチェックポイントはアップロード待ちで、学習には実データセットとGPUが必要。S3チェックポイントは教師モデルの約7倍のperplexityで、長い生成では一貫性が不安定と報告されている。README記載の測定値は独立検証していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2130301880605794600"]
fetched_at: "2027-01-02T02:30:21.906643+00:00"
---

# OpenPHOTON

## 出来ること

- 事前学習済みQwen3-0.6Bの28層を4段階に分け、新規のchunkerとconverterを加えて段階的に蒸留し、PHOTON階層へ変換する実装。READMEは、生成時に粗いenc2ストリームのみが伸びるKVキャッシュを持ち、ローカルデコーダーは小さな窓で動作すると説明している。README記載の設定では、2048トークン時の増加KVエントリー数を57,344から3,584に削減した測定結果が示されている。

## 目的・背景

- PHOTONをゼロから事前学習する代わりに、既存のQwen3-0.6Bを階層構造へ変換できるか調べるproof of concept。READMEでは完成済み・配布可能なモデルではないと明記している。

## 依存関係

- READMEには `pip install -e .` によるインストール手順がある。具体的な依存パッケージ一覧はこのREADME本文では確認できない。

## 実行条件

- smokeモードは小規模で実データ不要。productionモードは実データセットとGPUが必要。READMEはAMD ROCmのMI300Xでコード変更なしに動作したと報告し、環境設定上の注意点を `docs/ROCM.md` に案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は `pip install -e .` の後、`python scripts/run_s1.py --mode smoke`、`python scripts/run_s2.py --mode smoke`、`python scripts/run_s3.py --mode smoke` を実行する。推論例では `load_openphoton`、`generate`、`kv_footprint` を利用する。README記載時点でHugging Faceチェックポイントはアップロード待ちのため、学習済みのローカルチェックポイントを読み込む方法も示されている。

## 変更履歴

- 2027-01-02: 初回登録
