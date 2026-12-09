---
name: "Qwen4-35B-A3B 8GB VRAM tuning"
genre: "model-serving"
url: "https://github.com/hslion111/qwen4-35b-8gb-vram-tuning"
flags: ["unverified"]
risk_notes: "記載された性能値と手順の実用性・再現性は独立に確認していない。性能は作者のRTX 4060 Laptop、Ryzen 9 7945HX、64GB環境での報告であり、他の構成で同じ結果になるかは不明。"
repo: "hslion111/qwen4-35b-8gb-vram-tuning"
stars: 5
forks: 0
open_issues: 0
size_kb: 2975
language: "Python"
created: "2026-12-08"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/xiangxiang103/status/2130266004458774883"]
fetched_at: "2026-12-09T23:36:15.939786+00:00"
---

# Qwen4-35B-A3B 8GB VRAM tuning

## 出来ること

- 作者は、Strataの動的ホットエキスパートキャッシュ、CPUでのコールドエキスパート処理、外置きPLEなどを使い、Qwen4-35B-A3Bを8GB VRAM環境で動かす設定例を掲載している。128K構成と32K＋MTP構成、256Kへの変更例がある。速度や安定性の数値はREADMEに記載された作者の報告。

## 目的・背景

- 作者は、8GB VRAMのRTX 4060 Laptopで35Bモデルを動かす際、VRAM超過によるWindowsのページングや低ビット量子化の品質低下に直面し、設定を調整した経緯を記録している。READMEによると、記載の測定はRTX 4060 Laptop、Ryzen 9 7945HX、64GB DDR5環境で行ったもの。

## 依存関係

- README記載の主力エンジンはStrata v0.2.28（control 0.1.75.2 / strata.exe 0.1.75.1）。モデルはunsloth/Qwen4-35B-A3B-GGUFのUD-IQ4_XS。32K＋MTP構成では256専門家版Q8_0 MTPが必要。READMEはWindows 11（WDDM）とNVIDIA CUDA 13を記載している。前処理スクリプトはStrata上流リポジトリにあるとしている。

## 実行条件

- README記載の実測環境はWindows 11、RTX 4060 Laptop 8,188 MiB、Ryzen 9 7945HX、64GB DDR5-5600。128K例は`--max-context 131072 --pool-workers 8 --kv q4_0 --expert-cache 1600 --spec 2`。32K＋MTP例は`--max-context 32768 --pool-workers 8 --kv q4_0 --expert-cache 1600 --mtp <mtp_q8_dir> --spec 3`。作者は`--pool-workers 8`などの値がハードウェアに依存すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、StrataのディレクトリでUD-IQ4_XS GGUFを`python tools/qwen4_split_gguf.py "<path_to_iq4xs_00001.gguf>" "<prepared_model_dir>"`、続けて`python tools/iq_pack.py "<prepared_model_dir>"`で前処理する。MTP構成では`python tools/mtp_qwen4_rt.py "<path_to_mtp_256exp_q8_0.gguf>" "<prepared_model_dir>/mtp-rt-q8"`も実行する。最後にリポジトリ内の対応する`.bat`起動テンプレートのパスを置き換えて起動する。前処理スクリプトはStrata上流のものとREADMEに記載されている。

## 変更履歴

- 2026-12-09: 初回登録
