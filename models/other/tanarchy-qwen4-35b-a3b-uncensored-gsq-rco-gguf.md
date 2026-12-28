---
name: "Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF"
genre: "other"
url: "https://huggingface.co/tanarchy/Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF"
model: "tanarchy/Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF"
license: "apache-2.0"
downloads: 104910
likes: 21
created: "2026-12-07"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "拒否テストや性能値は配布者自身の測定報告で、独立検証ではありません。配布者は拒否挙動を除去し、未成年者を含む性的内容の要求にも応答したと報告しています。利用環境に応じた出力確認が必要です。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130802435174097302"]
fetched_at: "2026-12-28T07:43:49Z"
---

# Qwen4-35B-A3B-Uncensored-GSQ-RCO-GGUF

## 出来ること

- Qwen4-35B-A3BをベースとするGGUF量子化モデル。配布者は、拒否挙動を抑える編集を加え、IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_Sの4種類を提供すると説明しています。配布者のテストでは拒否テストのスコアが元モデルより低下していますが、結果は配布者自身の測定報告です。

## 目的・背景

- 配布者によると、注意層の出力から拒否方向を除き、編集した重みを元の量子化グリッドに再丸めした派生版です。v1.2では共有エキスパートへの編集を取りやめ、CJKトークン行に限定した言語修正を行ったと説明しています。

## 収録ファイル

- モデル本体は4量子化版で、ファイルサイズは約13.4～16.6 GB。各モデルの第2シャードに使うn-gramテーブルとvision projectorはこのリポジトリには再収録されておらず、配布者が案内するISTA-DASLabの配布物を別途利用します。既存のISTA量子化ファイル向けパッチも案内されています。

## 実行条件

- 配布者の手順はllama.cppを使用し、モデル本体、n-gramテーブル、vision projectorを揃えて起動します。記載の起動例ではIQ3_XXS、コンテキスト長131072、MTP speculative decodingを指定しています。配布者は一部の量子化版が16～24 GB GPU向けと説明していますが、必要なVRAMは量子化版や設定により異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのUsageにある手順では、Hugging Face CLIの`hf download`でモデルとISTA-DASLab側のn-gramテーブル、vision projectorを取得し、n-gramファイルを第2シャード名で隣接配置してから`llama-server`を起動します。Windowsではシンボリックリンクの代わりにコピーまたはリネームする方法も記載されています。

## 変更履歴

- 2026-12-28: 初回登録
