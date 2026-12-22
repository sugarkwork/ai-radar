---
name: "INTELLECT-4"
genre: "coding-agent"
url: "https://huggingface.co/PrimeIntellect/INTELLECT-4"
model: "PrimeIntellect/INTELLECT-4"
license: "mit"
downloads: 1099
likes: 125
created: "2026-12-18"
updated: "2026-12-19"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134470356266103156"]
fetched_at: "2026-12-21T12:02:00Z"
---

# INTELLECT-4

## 出来ること

- 長時間のコーディングや知識作業向けのテキスト生成モデル。作者によれば、永続的なPython環境でコードを書き、ツール呼び出し、文脈の圧縮、サブエージェントへの委任を行う。

## 目的・背景

- DeepSeek-V4-Flash-Baseを追加学習したMoEモデル。公式カードでは総284B、稼働13Bパラメータ、文脈長1Mトークンと説明される。作者はPrime Agentでの利用を推奨。評価結果は作者による報告で、比較対象には異なるハーネスが使用されている。

## 収録ファイル

- 公式カードはMXFP8版とBF16版への案内を掲載。対象リポジトリの既定の精度はMXFP8。

## 実行条件

- 公式カードによれば専用のrenderersレンダラーを使用し、Jinjaチャットテンプレートはない。推論強度はlow、high、max。vLLMの公開レシピは8×B200を既定構成として掲載している。最小必要構成は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードからPrime Agentを利用する。vLLMで配信する場合は https://recipes.vllm.ai/PrimeIntellect/INTELLECT-4 の構成例を参照。専用トークナイザー、推論パーサー、ツール呼び出しパーサーを指定する。

## 変更履歴

- 2026-12-22: 初回登録
