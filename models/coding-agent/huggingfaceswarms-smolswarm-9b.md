---
name: "SmolSwarm-9B"
genre: "coding-agent"
url: "https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B"
model: "HuggingFaceSwarms/SmolSwarm-9B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードでは学習データは競技数学とされ、数学以外のタスクや多言語性能は評価されていません。日本語対応は不明です。性能値は作者による評価報告であり、独立実測ではありません。"
downloads: 1977
likes: 331
created: "2026-12-15"
updated: "2026-12-17"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134185478941286440"]
fetched_at: "2026-12-22T12:22:24Z"
---

# SmolSwarm-9B

## 出来ること

- Qwen3.5-9Bを自己蒸留で調整し、共有メッセージボードを使う複数エージェントの協調向けにした9Bモデル。各エージェントが同じ問題に取り組み、計画や途中結果を共有して互いの解答を確認する設計です。作者はAoPS-400で4エージェント時の正答率76.0%と報告しています。これは作者側の評価結果で、独立した実測ではありません。

## 目的・背景

- 単独エージェント中心に学習されたモデルで協調が起こりにくいという課題に対し、成功した協調軌跡を使った自己蒸留で、少数エージェントのトークン効率を高める研究モデルとして作られました。

## 収録ファイル

- モデル重み、設定、トークナイザー等は公式モデルページのFilesから確認できます。学習・評価コードとデータセットは別の公式資料として案内されています。

## 実行条件

- モデルカードはTransformers v5の最近のリリースを要求し、例ではPyTorch、bfloat16、CUDAを使います。vLLMでのサービング例も掲載されています。協調実行の作者環境はLegionとPi coding-agent harnessで、各エージェントにLinuxサンドボックス、Python、共有メッセージボードを用意しています。チーム構成やプロンプト等の条件が異なる場合、結果も異なる可能性があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersの例では `pip install -U transformers` の後、`AutoTokenizer.from_pretrained("HuggingFaceSwarms/SmolSwarm-9B")` と `AutoModelForImageTextToText.from_pretrained(..., dtype=torch.bfloat16).to("cuda")` でロードします。チャットテンプレート適用時は学習・評価に合わせ `enable_thinking=False` を指定して生成します。モデル単体のロード例と、Legion等でメッセージボードを共有するスウォーム実行例はモデルカードに掲載されています。

## 変更履歴

- 2026-12-22: 初回登録
