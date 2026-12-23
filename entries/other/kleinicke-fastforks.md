---
name: "fastforks"
genre: "other"
url: "https://github.com/kleinicke/fastforks"
flags: ["unverified"]
risk_notes: "投稿にある「SAM 3.1対応」はREADMEでは確認できず、READMEに記載されたのはSAM 3です。ComfyUIノードの導入手順や各モデルの商用利用条件の詳細は、添付READMEの範囲では確認できません。"
repo: "kleinicke/fastforks"
stars: 82
forks: 5
open_issues: 0
size_kb: 293165
language: "Python"
created: "2026-11-03"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 28
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135501175063785772"]
fetched_at: "2026-12-23T07:11:42.622160+00:00"
---

# fastforks

## 出来ること

- 公式READMEは、深度推定、セグメンテーション、背景除去、OCR、フレーム補間、アップスケール、姿勢推定などの画像・映像系タスクを挙げています。SAM 3のテキスト概念によるセグメンテーションとFlorence-2のvision-language機能も記載されています。READMEによると、モデルIDを指定して読み込み、元ネットワークの出力を得る構成です。

## 目的・背景

- 公開済みのvisionモデルを一つのAPIから利用できるようにし、対応環境ではCUDAまたはMetalカーネルを使う、というREADMEの説明です。README掲載のベンチマーク要約ではportable比の中央値1.6倍などをプロジェクト側が報告しています。個々のモデルや利用環境での速度を保証するものではありません。

## 依存関係

- READMEはportableバックエンドをPyTorchで実行すると説明しています。モデルによっては追加の依存関係が必要で、例として分類・深度・検出・セグメンテーションでは `pip install "fastforks-core[torchvision]"` を挙げています。

## 実行条件

- READMEによると、portableはCPU、NVIDIA CUDA、Apple MPSで検証済みで、Apple siliconでは多くのモデルにMLX版もあります。CUDAカーネルはNVIDIA sm_80以降、LinuxまたはWindows x86-64が条件です。対応するGPU・ドライバーでない場合、`mode="auto"` はportableを選びます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`from fastforks import stereo` の後、`stereo.load("igev-stereo-sceneflow")` でモデルを読み込み、`model("left.png", "right.png")` を呼び出します。CPUを指定する場合は `stereo.load("igev-stereo-sceneflow", device="cpu")` とします。READMEにはComfyUIノードとしての提供も記載されていますが、添付範囲には導入手順はありません。

## 変更履歴

- 2026-12-23: 初回登録
