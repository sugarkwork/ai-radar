---
name: "Tideway"
genre: "model-serving"
url: "https://github.com/Afterglow231/Tideway"
repo: "Afterglow231/Tideway"
stars: 15
forks: 1
open_issues: 0
size_kb: 29349
language: "Python"
created: "2026-11-07"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123280110367162692"]
fetched_at: "2026-12-24T16:26:13.771741+00:00"
---

# Tideway

## 出来ること

- GPU VRAM、ホストRAM、NVMe SSDを連携させ、メモリに収まらないMoEモデルの推論を行うランタイム。READMEでは、prefill時に次の層の重み転送と現在の層の計算を重ね、decode時には不足したexpertを固定VRAM領域へ読み込みつつpiecewise CUDA Graphsを使う構成を説明している。

## 目的・背景

- READMEによると、prefill時のSSD読み込みの競合と、decode時にexpertが見つからない場合の実行オーバーヘッドを軽減するため、推論フェーズに応じてメモリ配置を切り替える。README記載の性能比較値は作者側の評価結果であり、この候補の資料だけから独立に再測定した結果とは確認できない。

## 依存関係

- README記載の要件はLinux、Python 3.12以降、NVIDIA GPU、CUDA 13 Toolkit、GCC。

## 実行条件

- READMEの例では、NVMe上に置いたQwen3.6-35B-A3B BF16のsafetensorsチェックポイントを指定して実行する。例示された12 GiBのRAM予算では、初期化時に一時expert領域1.5 GiBを使い、その解放後に8.5 GiBのpinned expert cacheを割り当てる。WSL2はpinning制限があり未テストとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、Python 3.12の仮想環境を作成して有効化、`python -m pip install -e .`、`python scripts/build_backend.py`を実行する。次に`MODEL`をローカルのQwen3.6-35B-A3B BF16 safetensorsチェックポイントへ設定し、`python scripts/run_tideway.py --model "$MODEL" --ram-gib 12 --dry-run`でメモリ計画を確認後、`--prompt "Explain how a page cache works."`を付けて実行する。

## 変更履歴

- 2026-12-24: 初回登録
