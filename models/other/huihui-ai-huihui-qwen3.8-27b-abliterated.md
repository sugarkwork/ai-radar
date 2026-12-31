---
name: "Huihui-Qwen3.8-27B-abliterated"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated"
model: "huihui-ai/Huihui-Qwen3.8-27B-abliterated"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "作者はこの実装を粗いproof-of-conceptと説明している。拒否低減の程度や元モデル性能の維持は独立に確認できず、ハードウェア要件と対応言語もモデルカードから確定できない。作者は安全フィルタが大幅に低減されている可能性と、出力の確認を推奨している。"
downloads: 27894
likes: 960
created: "2026-08-16"
updated: "2026-08-24"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2125893681244782836"]
fetched_at: "2026-12-31T09:00:00+00:00"
---

# Huihui-Qwen3.8-27B-abliterated

## 出来ること

- モデルカードでは、Qwen3.8-27Bをabliterationしたモデルとして紹介され、Transformers経由の利用例とOllamaでの起動例が示されている。モデルカードの記述によると、変更対象はレイヤー18〜51で、MTPと視覚部分は変更していない。拒否の低減量や性能維持の程度を示す独立ベンチマークは確認できない。

## 目的・背景

- 作者は拒否を取り除くための試作的な実装と説明している。モデルカードは、安全フィルタが大幅に低減されている可能性、出力にセンシティブまたは不適切な内容が含まれる可能性を挙げ、生成結果の確認を勧めている。

## 収録ファイル

- 公式リポジトリはSafetensors形式で、カード上のモデルサイズ表記は28B params、テンソル型はBF16。投稿にあるGGUF量子化版の説明はこの指定モデルの公式カードでは確認できないため、ここでは対象に含めない。

## 実行条件

- モデルカードにはTransformersを使う例があり、ライブラリの導入例として transformers と accelerate の更新コマンドが掲載されている。Ollamaでは最新版を使うよう案内している。必要なGPU・メモリ量、対応言語、実際の速度は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載のOllama例: `ollama run huihui_ai/Qwen3.8-abliterated`。Transformersで読み込む例もモデルカードに掲載されている。実行条件や出力品質は環境と設定に依存し、実機での動作は確認していない。

## 変更履歴

- 2026-12-31: 初回登録
