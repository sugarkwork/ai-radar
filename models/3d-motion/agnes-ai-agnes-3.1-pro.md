---
name: "Agnes 3.1 Pro"
genre: "3d-motion"
url: "https://huggingface.co/Agnes-AI/Agnes-3.1-Pro"
model: "Agnes-AI/Agnes-3.1-Pro"
license: "other"
downloads: 65
likes: 263
created: "2026-12-31"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "3D生成の品質・再現性や、記載された学習・レンダー検証の効果は独立確認されていない。公式カード掲載のベンチマークは内部評価を含み、条件が異なる他モデルとの直接比較には限界がある。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139293124132278627"]
fetched_at: "2027-01-02T10:27:27.371545+00:00"
---

# Agnes 3.1 Pro

## 出来ること

- 公式モデルカードは、3D生成、画像・動画入力、テキスト出力、ネイティブなツール呼び出しを機能として記載。配布者によれば、自然言語の説明からブラウザーでリアルタイム動作する3D作品を生成し、ハーネスと組み合わせてモデリングツールを操作し、参照写真とレンダーを照合しながら形状や表面を調整する用途も想定されている。これらの生成品質や効果は独立実測ではない。

## 目的・背景

- 公式説明では、幾何構造・比率・空間配置の理解を高めるための専用3D学習を行い、視覚理解、コード生成、ツール実行、レンダー検証、自己修正を含むタスク軌跡で学習したとしている。これは配布者による開発・学習内容の説明。

## 収録ファイル

- 公式カードによると、BF16重みは139個のSafetensors shard（約396 GB）で、重みのほか独自Transformers実装、tokenizer、chat template、画像・動画processor、vLLM plugin、README、LICENSEを含む。

## 実行条件

- 公式カードは、vLLM 0.32以降またはTransformers 5.19以降を案内。BF16重みにはKV cache前で約345 GBのGPUメモリ、ngram表用に約100 GBのホストRAM、ローカル保存に少なくとも400 GBが目安とされ、例として8枚の80 GB以上GPUまたは4枚の180 GB GPUを挙げる。実際の必要量はコンテキスト長や負荷で変わる。Transformers利用時はtrust_remote_codeが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのQuickstartでは、vLLMでリポジトリを取得し同梱pluginをPYTHONPATHに加えてvllm serveを起動する方法と、TransformersのAutoProcessor / AutoModelForCausalLMから読み込む方法を掲載。コード実行前に同梱カスタムコードを確認するよう明記されている。モデル本体の実行確認はこの調査では行っていない。

## 変更履歴

- 2027-01-02: 初回登録
