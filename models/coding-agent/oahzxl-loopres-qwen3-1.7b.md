---
name: "LoopRes-Qwen3-1.7B"
genre: "coding-agent"
url: "https://huggingface.co/oahzxl/LoopRes-Qwen3-1.7B"
model: "oahzxl/LoopRes-Qwen3-1.7B"
license: "mit"
downloads: 1643
likes: 8
created: "2026-11-23"
updated: "2026-12-20"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2125583800797397091"]
fetched_at: "2026-12-28T23:14:07Z"
---

# LoopRes-Qwen3-1.7B

## 出来ること

- Qwen3-1.7B-Baseを基にしたテキスト生成モデル。配布者のモデルカードには、数学・コードの評価スコアと、Transformers経由での利用例が掲載されています。

## 目的・背景

- LoopResは、事前学習済みLLMをファインチューニングしてループ型Transformerにし、以前のループ出力を参照するloop residualsを導入する手法です。公式リポジトリと論文では、計算量2倍時のQwen3-1.7B-BaseのSFT比29.1%向上、3系列6モデル・9ベンチマークでの改善を報告しています。これらは著者側の評価報告で、独立した実測ではありません。

## 収録ファイル

- Hugging Face上のoahzxl/LoopRes-Qwen3-1.7Bモデルチェックポイント。モデルカードによると、3ループステップ、レイヤー7〜21を2ブロックで使用し、Qwen3-8Bの応答データで12,000ステップ学習されています。

## 実行条件

- 公式READMEはPython 3.11、transformers 5.2、torch 2.10の環境を案内し、インストール後にflash-attnを追加する手順を掲載しています。モデルカードのTransformers例ではLoopResリポジトリのloopresパッケージを先にインストール・importし、CUDAへモデルを移しています。必要なGPUメモリなどの具体的な最低要件は確認できませんでした。

対応言語: モデルカードのタグはEnglish。自然言語の対応範囲を明示した仕様は確認できず、対応言語は不明。（出典: https://huggingface.co/oahzxl/LoopRes-Qwen3-1.7B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式LoopResリポジトリをインストールしてloopresをimportし、AutoModelForCausalLM.from_pretrained("oahzxl/LoopRes-Qwen3-1.7B", dtype="auto").cuda().eval()とAutoTokenizer.from_pretrained(...)で読み込みます。モデルカードにはchat templateを使った入力整形とmodel.generateによる生成例もあります。

## 変更履歴

- 2026-12-28: 初回登録
