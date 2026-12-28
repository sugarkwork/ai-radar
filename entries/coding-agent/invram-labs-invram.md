---
name: "InVRAM / BitLift"
genre: "coding-agent"
url: "https://github.com/invram-labs/InVRAM"
repo: "invram-labs/InVRAM"
license: "unknown"
stars: 1
language: "Python"
created: "2026-12-07"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 3182
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・精度・VRAM値は作者側の報告で、この確認ではログや実機を独立検証していない。READMEはAGPL-3.0と記載する一方、API測定値のlicenseはunknown。対象版のライセンス条件は別途確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130516575480332557"]
fetched_at: "2026-12-28T19:43:58.672197+00:00"
---

# InVRAM / BitLift

## 出来ること

- READMEによると、低ビット重みのパッキングと復元、LoRA SFT、フルウェイト更新方式、検証器付きRLのスクリプトを提供。カスタムJSONLデータやPython検証器を使う例も掲載。

## 目的・背景

- READMEは、限られたGPUメモリで低ビットの代理重みを使って学習し、学習差分を未変更の4・8・16ビット重みに移す手法として説明している。記載された性能やメモリ削減値は作者側の報告。

## 依存関係

- READMEの導入例は `pip install -e .`。依存パッケージの詳細は、提供されたREADME本文では確認できない。

## 実行条件

- READMEにはGPU VRAM 8～32 GB向けのガイド案内と、27Bモデルを約12 GB VRAMで学習する実行例がある。記載された実行例の実環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得後 `pip install -e .` を実行。動作確認例として `python scripts/demo_bitlift.py` が記載されている。SFT実行例は `python scripts/reproduce_bitlift_sft.py --model Qwen/Qwen2.5-1.5B --tier T3 --compare-16bit --compare-shrinkage`。

## 変更履歴

- 2026-12-28: 初回登録
