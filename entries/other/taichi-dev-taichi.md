---
name: "Taichi Lang"
genre: "other"
url: "https://github.com/taichi-dev/taichi"
repo: "taichi-dev/taichi"
license: "Apache-2.0"
stars: 28513
language: "C++"
created: "2016-11-24"
updated: "2026-10-05"
forks: 2388
open_issues: 925
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 60269
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135227328095559882"]
fetched_at: "2026-12-22T05:15:55.870117+00:00"
---

# Taichi Lang

## 出来ること

- Pythonに組み込まれた命令型の並列プログラミング言語。数値計算をCPUまたはGPU向けのネイティブ命令へJITコンパイルする。READMEは物理シミュレーション、数値計算、AR、AI、ビジョン、ロボティクスなどを用途として挙げている。

## 目的・背景

- Pythonに近い構文とPythonエコシステムとの連携を掲げ、数値計算を高性能に実行するための言語として説明されている。

## 依存関係

- READMEはPythonとpipによる導入を案内している。追加依存パッケージの一覧はREADMEに記載なし。

## 実行条件

- README記載の前提条件は64-bit Python 3.6〜3.10。OSはWindows、Linux、macOS。バックエンドはx64/ARM CPU、CUDA、Vulkan、OpenGL 4.3以降、Apple Metalを列挙し、WebAssemblyは実験的としている。記載条件が現行配布版にも当てはまるかは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `pip install --upgrade taichi` でインストールし、Pythonコードで `import taichi as ti` と `ti.init(arch=ti.gpu)` を実行する。READMEにはJulia集合を描画する例も掲載されている。手順は公式READMEを出典とするが、この候補の確認では実機実行や再現性を検証していない。

## 変更履歴

- 2026-12-22: 初回登録
