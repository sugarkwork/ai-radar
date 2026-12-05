---
name: "ttf-ternary"
genre: "other"
url: "https://github.com/oguzeldereli/ttf-ternary"
flags: ["unverified"]
risk_notes: "ライセンスは取得情報で不明。README記載の機能・性能・実験結果は作者による説明で、独立した実測として確認していない。 GitHub APIでライセンスを確認できていません。"
repo: "oguzeldereli/ttf-ternary"
stars: 53
forks: 6
open_issues: 0
size_kb: 78425
language: "Python"
created: "2026-08-31"
updated: "2026-12-05"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120760006257615321"]
fetched_at: "2026-12-05T18:18:43.511864+00:00"
---

# ttf-ternary

## 出来ること

- READMEでは、重みを {-1, 0, +1} の三値で保持し、全精度のマスター重みを使わずに言語モデルを学習する手法として説明されている。TTFはAdam正規化勾配を低ランクのリーキー積算器に通し、閾値を越えたときに重みを一段階変える仕組みとされる。Llama系、Qwen3.5/3.8、BitNet b1.58などに対応するとの記載がある。これらの機能説明はREADMEに基づき、独立検証していない。

## 目的・背景

- READMEは、学習中の重みを三値のまま保持し、オプティマイザー状態を低ランク化することで、全精度マスター重みを使わない学習を目指すと説明している。性能値や必要GPUメモリの記載は作者による報告であり、独立実測ではない。

## 依存関係

- README記載の学習要件はLinux、NVIDIA GPU（CUDA）、Python 3.11以上、PyTorch 2.13以上（Tritonを含む）。Qwen3.5/3.8用の追加依存は `[qwen]`、データ用スクリプトは `[data]`、テスト用は `[test]`。`spanqr` は任意依存。

## 実行条件

- READMEでは学習はLinux上のNVIDIA GPU（CUDA）を要し、macOSとWindowsでの学習は未対応とされている。CPUはテストスイート用。学習済みモデルの実行には別リポジトリのttf-homeを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモ手順：`pip install "ttf-ternary[data] @ git+https://github.com/oguzeldereli/ttf-ternary"` で導入し、`python3 scripts/data/prep_wiki.py 2e7 --tokenizer llama --val_tokens 1000000 --out_prefix data/demo` でデータを準備する。続けて `python -m ttf.train --recipe demo-15m --out-dir runs/demo-ttf` で学習する。コマンドはREADMEに記載された手順で、実行・再現性は未確認。

## 変更履歴

- 2026-12-05: 初回登録
