---
name: "tufazip v2"
genre: "other"
url: "https://github.com/Tufalabs/tufazip"
repo: "Tufalabs/tufazip"
license: "MIT"
stars: 1083
language: "Python"
created: "2026-09-03"
updated: "2026-11-21"
forks: 74
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 4334
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行条件はLinux x86-64、NVIDIA B200 GPU 2基、GCC、CUDA 13.0、cuDNN 9.20、Python 3.12.3、uv。圧縮・展開時間やサイズは作者の提出データであり、独立実測ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124925956720840758"]
fetched_at: "2026-12-27T16:07:08.032386+00:00"
---

# tufazip v2

## 出来ること

- enwik9-v2.binを決定的に展開する。READMEは入力アーカイブのサイズを100,958,324 bytes、展開後のenwik9を1,000,000,000 bytesと記載している。

## 目的・背景

- 大規模テキスト圧縮ベンチマークenwik9の圧縮結果を提出するプロジェクト。READMEの提出データでは、圧縮データ100,958,324 bytesとデコーダーZIP 4,430,029 bytesを合わせた順位対象サイズを105,388,353 bytesとしている。

## 依存関係

- README記載: Linux x86-64、表示GPUがNVIDIA B200 2基ちょうど、GCC、CUDA 13.0、cuDNN 9.20、Python 3.12.3、uv。提出データのランタイム欄にはNumPy 2.4.6、PyTorch 2.12.0+cu130も記載されている。

## 実行条件

- README記載の実行環境はLinux x86-64とNVIDIA B200 2基。展開にはPython 3.12.3、CUDA 13.0、cuDNN 9.20などが必要。デコード状態の保存先は任意で、中断時は同じコマンドを再実行して再開する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `uv sync --frozen --python 3.12.3` を実行し、続けて `uv run --frozen --python 3.12.3 ./tufazip /path/to/enwik9-v2.bin /path/to/enwik9 /path/to/state` を実行する。最後のstateディレクトリは任意。

## 変更履歴

- 2026-12-27: 初回登録
