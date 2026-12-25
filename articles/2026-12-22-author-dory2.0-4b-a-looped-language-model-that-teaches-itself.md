---
name: "Dory2.0 4B: A Looped Language Model That Teaches Itself"
genre: "article"
url: "https://research.nvidia.com/labs/nemotron/dory2.0/"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/yttySs/status/2135623779003097144"]
fetched_at: "2026-12-25T01:29:21.946797+00:00"
---

# Dory2.0 4B: A Looped Language Model That Teaches Itself

## テーマ

- NVIDIAの4Bパラメータ言語モデルDory2.0。入力14層、共有の再帰ブロック24層、出力14層で構成され、共有ブロックをトークンごとに1～4回実行する。推論時にループ数を調整し、計算量と精度のバランスを選べる。BF16・NVFP4・GGUFの重みへのリンクが記事にある。

## 著者の主張

- NVIDIAの評価ではSWE-bench Verifiedが1ループ47.1、2ループ61.5、3ループ64.1、4ループ65.5。AIME25は74.8から94.6へ上昇。13ベンチマーク中10件で、2ループの推定タスク成功当たりコストが1ループを下回ったと報告。深いループの同一モデルを教師にするdepth distillationも説明している。

## 裏取り・注意点

- 記事と公式BF16モデルカードで構造、数値、配布形式を照合した。スコアはNVIDIAによる測定で、モデルカードによれば各設定は単一実行。ループ増加はトークン当たりの計算量を増やす。全比較モデルや全タスクを上回るという意味ではない。公式カードはvLLM・llama.cppの対応が公開レビュー中であるとして、対応ブランチの利用方法を示している。独立実測は未実施。

対応言語: BF16モデルカードは対応言語を英語とし、英語およびコード用途を想定。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA Research公式記事：https://research.nvidia.com/labs/nemotron/dory2.0/ （2026-12-22公開）
NVIDIA公式BF16モデルカード：https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16/blob/main/README.md
NVIDIA公式GGUF配布：https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF

## 変更履歴

- 2026-12-25: 初回登録
