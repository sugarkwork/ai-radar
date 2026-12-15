---
name: "Inkling-2-Mini GSQ-RCO GGUF"
genre: "model-serving"
url: "https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF"
model: "ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF"
license: "apache-2.0"
downloads: 445495
likes: 1181
created: "2026-11-26"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "投稿の学習速度1.8〜3.1倍、VRAM約50%削減、精度低下なしという主張は、指定されたGGUFの推論性能を示すものではない。モデルカードが報告するIQ3_Sのベンチマークはreasoning effort xhighで測定された配布者の評価結果であり、独立検証ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/0x0SojalSec/status/2126481478288892402"]
fetched_at: "2026-12-15T08:30:51Z"
---

# Inkling-2-Mini GSQ-RCO GGUF

## 出来ること

- Inkling-2-MiniをGSQとRCOでテンソルごとに異なる精度へ量子化した、標準GGUF形式のモデルをllama.cppで推論に利用できる。カード掲載のIQ3_Sは3.50 bpw、合計11.43 GB。配布者の評価では、AIME25・GPQA-Diamond・LiveCodeBench v6のタスク平均でベースモデル比99.2%。

## 目的・背景

- ISTA-DASLabの説明では、GSQが各テンソルを候補の量子化型で量子化し、RCOが総サイズ予算に合わせてテンソルごとの量子化型を割り当てる。選択したテンソルを組み合わせて標準GGUFを構成する。

## 収録ファイル

- モデルカードには4種類のGGUFビルドが掲載されている。IQ2_Sは8.98 GB、Q2_K_XLは9.79 GB、IQ3_XXSは10.61 GB、IQ3_Sは11.43 GB。別ファイルとしてビジョンプロジェクターと任意のDSparkドラフトモデルも案内されている。

## 実行条件

- GGUFの実行にはllama.cpp b12611以降が必要とモデルカードに記載されている。掲載のファイルサイズはビルドごとに異なる。利用可能なハードウェアは実行環境や設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例では、Hugging Face CLIでビルドを取得し、llama.cppの`llama-cli -m Inkling-2-Mini-GSQ-RCO-IQ3_S.gguf -p "Explain mixed-precision quantization." -ngl 99`で実行する。カードには`llama-server`を使う例もある。

## 変更履歴

- 2026-12-15: 初回登録
