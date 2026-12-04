---
name: "Fine-tuning Inkling 2 Mini Guide"
genre: "article"
url: "https://unsloth.ai/docs/models/inkling-2-mini/fine-tuning"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "速度・VRAM・精度の比較値はUnslothが記載したベンチマーク結果であり、独立検証は未確認。結果はGPU、コンテキスト長、設定に依存する。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/0x0SojalSec/status/2126481478288892402"]
fetched_at: "2026-11-28T14:33:40.166899+00:00"
---

# Fine-tuning Inkling 2 Mini Guide

## テーマ

- Unslothを使ってThinking Machines LabのInkling 2 Miniをファインチューニングする手順と、実行時のメモリ・マルチGPU設定を解説するガイド。

## 著者の主張

- UnslothはHugging Face TRLとの比較で1.8～3.1倍の学習速度と約50%少ないVRAMを達成し、精度低下なしと説明している。無料のKaggleおよびColabノートブックを案内している。これらの性能値は配布元の報告。

## 裏取り・注意点

- ガイドにはA100 80GB、コンテキスト長2048で1.81倍、RTX PRO 6000 Blackwell、コンテキスト長1024で3.10倍というベンチマーク条件と値が掲載されている。公式のコード例では4-bit読み込み、最大系列長1024、LoRA設定を示す。1枚のT4では4-bit重みだけで約14.4GBのため不足し、Kaggleの2枚構成を案内。ベンチマークの独立再現性や「精度低下なし」の一般条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Fine-tuning Inkling 2 Mini Guide](https://unsloth.ai/docs/models/inkling-2-mini/fine-tuning)（手順、ノートブック、ベンチマーク）／[Unsloth Blog](https://unsloth.ai/blog)（Inkling 2 Miniの掲載日）

## 変更履歴

- 2026-12-04: 初回登録
