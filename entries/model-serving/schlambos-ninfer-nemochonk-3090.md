---
name: "NInfer · NemoChonk-3090"
genre: "model-serving"
url: "https://github.com/schlambos/ninfer-nemochonk-3090"
repo: "schlambos/ninfer-nemochonk-3090"
license: "Apache-2.0"
stars: 10
language: "C++"
created: "2026-12-18"
updated: "2026-12-21"
forks: 4
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 69046
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134394625037058417"]
fetched_at: "2026-12-21T16:59:39.696840+00:00"
---

# NInfer · NemoChonk-3090

## 出来ること

- READMEでは、Mistral 5 Nano系の95B MXFP4 MoEモデルを単一のRTX 3090（24 GB VRAM）と32 GBシステムRAMで動かすための推論最適化を説明している。VRAMとRAMへのエキスパート配置、ホットエキスパートの固定、密行列の量子化、Ampere向けデコード・プリフィルカーネル、CPU側の読み込みとキャッシュを扱う。

## 目的・背景

- READMEによると、約45 GiBのルーティングエキスパートと約58 GiBのモデル成果物を24 GB VRAM・32 GB RAM環境で扱う際のメモリ不足、NVMe読み込み、デコードや同期の負荷を減らすことが目的。

## 依存関係

- READMEに記載された対象モデルはmistralai/NemoChonk-Nano-95B-A7B-Preview。NVMe SSDを推奨条件として挙げ、GPUはNVIDIA RTX 3090（Ampere sm_86）を対象としている。ビルド依存パッケージの一覧は確認できる範囲のREADME本文に見当たらない。

## 実行条件

- README記載の対象はRTX 3090（24 GB VRAM）、32 GBシステムRAMを目標とするLinux環境、NVMe SSD。RAM 64 GB以上にも拡張可能と説明している。モデルの最大コンテキスト長は262,144トークンと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 確認できるREADME本文には、取得からビルド・実行までの一連のコマンド手順は見当たらない。設定例として、`--dense-bits mixed`、`--lm-head-q6`、`--expert-lock`、`--expert-cache-adaptive`、`--expert-host-mib 26500`、`--host-cache-mib 512` を挙げている。実行に必要なビルド手順やモデル準備の手順はREADMEの確認できた範囲では特定できない。

## 変更履歴

- 2026-12-22: 初回登録
