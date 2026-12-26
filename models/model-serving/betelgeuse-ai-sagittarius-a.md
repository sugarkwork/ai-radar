---
name: "Sagittarius-A"
genre: "model-serving"
url: "https://huggingface.co/Betelgeuse-AI/sagittarius-a"
model: "Betelgeuse-AI/sagittarius-a"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "速度の数値は配布者が記載したRTX 3060 12 GB・i5-12400等の条件下での報告であり、独立実測ではない。動作対象はQwen4-35B-A3Bで、Betelgeuse側にもMXFP4ドラフト対応の現行ビルドが必要。"
downloads: 7303
likes: 17
created: "2026-12-10"
updated: "2026-12-10"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132597640277725220"]
fetched_at: "2026-12-26T13:02:13.021637+00:00"
---

# Sagittarius-A

## 出来ること

- Qwen4-35B-A3Bの推論で、DFlash2方式の投機的デコーディング用ドラフトヘッドとして使用する。配布者の説明ではドラフトがトークンブロックを提案し、ターゲットモデルが検証する。

## 目的・背景

- Betelgeuseで実際に使用するための5ブロックDFlash2ドラフトを、MXFP4量子化GGUFとして配布。作者は速度測定値を掲載しているが、ここでは作者報告として扱う。

## 収録ファイル

- README.md、sagittarius-a.svg、Qwen4-35B-A3B-DFlash2-MXFP4.gguf（配布元表示221 MB）。README記載の構造はGGUF dflash、5 draft blocks、81 tensors。

## 実行条件

- Betelgeuseのbel-serverで --spec-type draft-dflash2 を指定し、MXFP4ドラフト対応の現行ビルドを使用する。対象はQwen4-35B-A3B GGUF。Inkling DSparkのdraft-dsparkとは互換性がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元READMEの例では、ターゲットGGUFと本ドラフトGGUFを指定して bel-server を起動する。短いコンテキストの例には --spec-type draft-dflash2、-md Qwen4-35B-A3B-DFlash2-MXFP4.gguf、-ctkd bf16 -ctvd bf16、--spec-draft-adaptive が含まれる。バッチ検証は全プロンプトで逐次検証とビット単位一致しない場合がある。

## 変更履歴

- 2026-12-26: 初回登録
