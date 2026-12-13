---
name: "Open Vision Banana"
genre: "image-gen"
url: "https://github.com/OpenVisionBanana/OpenVisionBanana"
repo: "OpenVisionBanana/OpenVisionBanana"
license: "unknown"
stars: 221
language: "Python"
created: "2026-08-12"
updated: "2026-11-21"
forks: 15
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 5
size_kb: 9717
archived: false
flags: ["unverified"]
risk_notes: "APIで確認されたライセンスは unknown です。READMEにはベースモデルとの組み合わせが記載されていますが、利用条件を確定できるライセンス情報はこの資料では確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/Machinedelusion/status/2121409528965287937"]
fetched_at: "2026-12-13T00:25:12.332448+00:00"
---

# Open Vision Banana

## 出来ること

- 公式READMEによると、FLUX.2 [klein]を微調整したモデルで、プロンプトによりセマンティック・インスタンス・参照セグメンテーション、深度・表面法線推定、画像編集、テキストからの画像生成を行います。READMEはベンチマーク上の性能も報告していますが、ここでは著者らの報告として扱います。

## 目的・背景

- 画像生成モデルを公開データセットで知覚タスクに適応し、知覚結果をRGB画像として出力するレシピを提供します。READMEはデータ準備、学習、評価コードと重みの公開を説明しています。

## 依存関係

- READMEのQuick startでは、requirements.txtをインストールします。記載された例はPyTorch 2.11のCUDA 12.8ビルドを含む固定依存関係を使い、DiffusersのFLUX.2 Kleinパイプライン、PyTorch、Pillowを利用します。

## 実行条件

- READMEの例はPythonから実行し、device="cuda"、torch.bfloat16を指定しています。9Bモデルの推論例ではFLUX.2-klein-base-9BとOpen Vision Bananaの微調整済みtransformerを読み込み、CPU offloadを有効にします。オンラインデモはREADMEによるとZeroGPU上で9B non-zero-shotチェックポイントを実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、まず `python -m pip install -r requirements.txt` を実行します。次に、README掲載のPython例のようにFunAILab/Open-Vision-Bananaからtransformerを読み込み、対応する `black-forest-labs/FLUX.2-klein-base-9B` の `Flux2KleinPipeline` に渡します。入力画像とタスクを指定したプロンプトを与えて `pipe(...)` を実行し、出力を保存します。READMEには `scripts/infer.py` を使うコマンド例もあります。

## 変更履歴

- 2026-12-13: 初回登録
