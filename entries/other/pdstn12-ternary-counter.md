---
name: "Ternary Counter"
genre: "other"
url: "https://github.com/pdstn12/ternary-counter"
repo: "pdstn12/ternary-counter"
license: "MIT"
stars: 1
language: "Jupyter Notebook"
created: "2026-10-24"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 510
archived: false
flags: ["unverified"]
risk_notes: "効果・比較結果はREADMEが論文の結果として紹介する著者側の記述で、独立検証は未確認。RAM版トレーナーのGPU使用量と速度はREADMEで未計測と明記されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132252235933319415"]
fetched_at: "2026-12-26T21:37:41.987578+00:00"
---

# Ternary Counter

## 出来ること

- 三値LLM（重みが−1、0、+1）のファインチューニング用コードと手順を掲載。各重みにint8カウンタを持たせ、重みとカウンタをシステムRAMに置く更新方式を説明している。学習結果は変更された重みの位置と値を含むpatch.npzとして出力する。9Bモデル向けのGGUF用スクリプトも案内されている。

## 目的・背景

- READMEは、通常のファインチューニングで全重みの高精度コピーとoptimizer stateにGPUメモリが必要になる問題に対し、重みごとのカウンタで更新の票を蓄積する方式を説明している。論文PDFへのリンクも掲載されている。

## 依存関係

- READMEの手順はrequirements.txtを使う。具体的な依存パッケージやバージョンは、提供されたREADME本文では確認できない。

## 実行条件

- READMEにはCPUで実行するテスト手順と、学習コマンド例がある。RAM版トレーナーのGPU上での速度・VRAM使用量は未計測と記載。例にはTriLM 560M、BitNet b1.58 2B、Ternary Bonsai 2 9Bが登場する。その他の必要ハードウェア条件はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -r requirements.txt`を実行。2. CPUテストは`python tests/test_ram_counter.py`で実行。3. JSONLデータを用意し、README例の形式（各行に`prompt`と`completion`）で`python train.py --model ... --data train.jsonl --eval_data dev.jsonl --out runs/mine`を実行する。モデル名やタスクに応じた例はREADMEを参照。

## 変更履歴

- 2026-12-26: 初回登録
