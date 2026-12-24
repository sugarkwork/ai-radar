---
name: "ELIJAH-1.5M"
genre: "coding-agent"
url: "https://github.com/veriepicc/Elijah"
repo: "veriepicc/Elijah"
license: "Unlicense"
language: "HolyC"
created: "2026-11-30"
updated: "2026-12-03"
commit_cadence: "weekly"
archived: false
stars: 201
forks: 22
open_issues: 1
size_kb: 48934
commits_30d: 5
commits_90d: 5
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2136010492770423056"]
fetched_at: "2026-12-24T11:01:44.994004+00:00"
---

# ELIJAH-1.5M

## 出来ること

- READMEでは、TempleOS V5.03上でHolyCにより動作する1,509,696パラメータのTransformerとして説明されている。推論はF64参照経路またはQ8量子化重みを使い、KV形式をQ8/F64で切り替えられる。SSE2、AVX2、AVX-512BWまたはscalarの投影バックエンドを選択できる。チャット設定、サンプリング、ベンチマーク、統計表示などのコマンドも記載されている。

## 目的・背景

- READMEは、PyTorch、Python、libc、カーネルパッチを使わず、TempleOS V5.03内で学習から推論まで行う構成と説明している。README記載のモデル仕様は7層、埋め込み次元128、Qヘッド4/KVヘッド2、コンテキスト長128（YaRNで2048へ拡張）、byte-level BPE・語彙数1024。

## 依存関係

- READMEは「No PyTorch. No Python. No libc. No kernel patches.」と記載し、実行にはTempleOS V5.03を案内している。QEMU経由の起動例ではKVMを有効にしたqemu-system-x86_64を使用。外部アセンブラは実行に不要とREADMEにある。

## 実行条件

- READMEのQuick StartはTempleOS V5.03の導入、QEMU VMとFAT32ディスクイメージの作成、ソース・重み・データのコピー、ゲストでのマウント後に `#include "holyllama.HC";` を実行する手順。RAMガイドでは推論に1024 MB、事前学習/SFTに2048 MB、seq=2048のYaRNに4096 MB（6コア）または8192 MB以上（12～15コア）を示している。これらはREADMEの記載であり、独立した実行検証は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、TempleOS V5.03をQEMUで起動し、リポジトリの `src/holyllama.HC`、関連ソース、`weights/`、`data/` を含む128 MB FAT32ディスクイメージを作成してゲストに接続する。TempleOSでE:/をマウントし、`Cd("E:/");` と `#include "holyllama.HC";` を実行する。詳しいRAM・コア数条件は「実行条件」を参照。

## 変更履歴

- 2026-12-24: 初回登録
