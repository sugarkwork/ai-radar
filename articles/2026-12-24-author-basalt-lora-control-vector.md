---
name: "BasaltでLoRAアダプターとcontrol vectorをモデル別に適用する手順・検証記録"
genre: "article"
url: "https://github.com/jesdga95/basalt/pull/4231"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "対応範囲や速度・検証結果はPR作者が記載した報告であり、ここでは独立再現していない。作者はWindowsビルドを実行していないと明記している。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137448725039501719"]
fetched_at: "2026-12-28T15:07:02.829679+00:00"
---

# BasaltでLoRAアダプターとcontrol vectorをモデル別に適用する手順・検証記録

## テーマ

- BasaltでLoRAアダプターとcontrol vectorをモデルに適用する変更について、作者が設定例、対応形式、モデル別の検証範囲、ベンチマークをPR本文にまとめている。

## 著者の主張

- PR本文によると、PEFTディレクトリ、llama.cpp LoRA GGUF、control vector GGUFを扱い、複数アダプターをモデル名ごとに設定できる。設定例では各aliasにbaseとadapterを指定し、リクエストのmodelで選択する。非対応の対象や別モデル向けのファイルは起動時に拒否すると説明している。作者記載の検証では、Qwen4-35B-A3B、Qwen3.8-Flash-Next、Mistral 5 Nano、Muse Glimmer 1.5、DeepSeek 4.1について、モデルごとに異なる範囲のテストを実施。RTX 5090等での速度比較、パリティ・マイクロベンチ・品質確認の結果も記載されている。

## 裏取り・注意点

- PR本文には設定例と検証条件があり、技術情報の一次資料として確認できる。速度値や対応範囲は作者の報告であり独立実測ではない。モデルごとに未検証項目が異なり、DeepSeek 4.1はアダプターを使った実行が未実施と記載。Windowsビルドも未実行。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人のGitHub PR本文。

## 変更履歴

- 2026-12-28: 初回登録
