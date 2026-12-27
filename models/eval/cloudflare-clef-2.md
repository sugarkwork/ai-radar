---
name: "Cloudflare Clef 2"
genre: "eval"
url: "https://huggingface.co/Cloudflare/clef-2"
model: "Cloudflare/clef-2"
license: "apache-2.0"
downloads: 7897
likes: 691
created: "2026-12-08"
updated: "2026-12-11"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2131922861757755522"]
fetched_at: "2026-12-27T06:26:16Z"
---

# Cloudflare Clef 2

## 出来ること

- テキスト、JSON、画像などの状態情報と、選択肢などを定義した型付き質問を受け取り、複数の質問への確率付き回答を一度の推論で返す意思決定モデル。Cloudflareのモデルカードでは自由形式の文章生成を行わないと説明されている。Workers AI版は最大32枚の画像を受け付ける。

## 目的・背景

- CloudflareはClef 2を分類、推論、ツール選択などの意思決定タスク向けモデルとして発表している。公式発表のベンチマーク表では、MMLU-Pro 91.0、When2Call 96.7、PhishNChips 99.8（いずれもClef 2の公表スコア）。評価条件や他の利用環境での再現性は、この数値だけからは判断できない。

## 収録ファイル

- モデルカードに、バックボーンの重みと設定ファイル、joint schema headの重み・設定、記録のエンコードや推論に使うPythonファイル、トークナイザー関連ファイルが記載されている。

## 実行条件

- モデルカード記載のローカル実行例はTransformers、vLLM、SGLang、Dockerなど。Transformers例ではtransformersとaccelerateを使用する。バックボーンはQwen4-35B-A3BのBF16と説明されており、必要な計算資源は環境に依存する。Cloudflare Workers AIではコンテキスト上限65,536トークン、入力100万トークンあたり0.24ドル、出力トークン課金なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、TransformersのAutoProcessorとAutoModelForMultimodalLMでモデルを読み込むか、vLLM等でサーバーを起動する。Cloudflare Workers AIではモデルID「@cf/cloudflare/clef-2」を指定し、System One APIまたはWorkers AIのバインディング／REST APIから利用する。質問はnoul、choice、scoreなどの型付きスキーマで指定する。

## 変更履歴

- 2026-12-27: 初回登録
