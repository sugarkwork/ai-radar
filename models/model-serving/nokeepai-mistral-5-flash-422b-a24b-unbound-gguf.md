---
name: "Mistral 5 Flash Unbound GGUF"
genre: "model-serving"
url: "https://huggingface.co/nokeepai/Mistral-5-Flash-422B-A24B-Unbound-GGUF"
model: "nokeepai/Mistral-5-Flash-422B-A24B-Unbound-GGUF"
license: "other"
downloads: 8
likes: 6
created: "2026-12-21"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "投稿者が示すFlashの明示的拒否率・MMLU・GPQA・HumanEvalの値は、確認したMistral公式資料では同じ条件の個別裏付けがない。公式資料の安全評価値は別の評価対象であり、これらの値の裏付けにはならない。対象GGUFページ本文を今回取得できず、配布ファイル一覧・容量と派生版固有の実行条件は未確認。公式READMEの手順はMistral公式チェックポイント向けで、このGGUF派生版への適用は確認できていない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135539793358663871"]
fetched_at: "2026-12-23T07:11:12Z"
---

# Mistral 5 Flash Unbound GGUF

## 出来ること

- Mistral公式モデルカードによると、Mistral 5 Flash Previewは総422.1B・有効24.1BパラメータのMoEモデルで、テキストと画像を入力しテキストを出力する。コンテキスト長は100万トークンで、reasoning effortはlow/high/maxを選べる。配布者はこの派生版をUnboundと説明している。

## 目的・背景

- 対象はMistral 5 Flash Previewを基にしたGGUF派生配布物。投稿者はFlashについて明示的拒否率0.0%、MMLU 91.3%、GPQA 88.4%、HumanEval 98.2%と報告している。評価条件と独立した裏付けは確認できないため、投稿者の報告値として扱う。

## 収録ファイル

- 対象はGGUF形式のモデル配布リポジトリ。今回、配布ページ本文から個々の量子化ファイルと容量は確認できなかった。

## 実行条件

- Mistral公式vLLM READMEはFlashの参照条件として、Blackwellで2基以上（4基推奨）、H200で4基、H100で8基を記載し、起動例ではモデル長1048576を指定している。これは公式チェックポイントとMistral保守のvLLM実装向けであり、このGGUF派生版の実行条件を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEにはMistral保守vLLM forkのインストールと、公式Flashチェックポイントを起動する手順がある。対象GGUF向けの具体的なコマンドや互換性は確認できていないため、公式手順をこの派生版に適用できるとは扱わない。

## 変更履歴

- 2026-12-23: 初回登録
