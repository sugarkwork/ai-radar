---
name: "Huihui-Qwen4-35B-A3B-abliterated-GGUF"
genre: "model-serving"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF"
model: "huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードは安全フィルタが大幅に低減され、出力に注意が必要と記載。モデルカードの定量化ファイル一覧とOllama側のSwift版タグ一覧は一致範囲を全件照合していないため、個別タグの対応関係は不明。実機での動作・性能は未検証。"
downloads: 4370322
likes: 861
created: "2026-12-09"
updated: "2026-12-13"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/support_huihui/status/2132301138087248338"]
fetched_at: "2026-12-26T21:10:06Z"
---

# Huihui-Qwen4-35B-A3B-abliterated-GGUF

## 出来ること

- Qwen4-35B-A3Bを基にしたabliteration済みGGUFモデル。作者は「拒否応答を取り除く」試験的実装と説明し、Ollamaでの実行例を案内している。作者の説明であり、拒否応答低減の程度を独立に測定した結果ではない。

## 目的・背景

- 作者の説明では、TransformerLensを使わずにLLMの拒否応答を除去する試み。変更対象は0-indexedのレイヤー3〜31。作者自身が粗いproof-of-conceptと位置づけている。

## 収録ファイル

- Hugging Faceの配布ページには複数の量子化形式が掲載され、ukisai-Swiftディレクトリの量子化版はukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF由来と記載。Ollama配布ページにはSwift-GSQ-RCO系を含むタグ一覧がある。個々のタグとHugging Face上のファイルの完全な対応は未確認。

## 実行条件

- Ollamaでは最新バージョンを使うよう作者が案内。Ollama配布ページに表示されたSwift量子化バリアントは約55〜58GB。必要メモリや実際のハードウェア適合性はこの確認範囲では確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Ollamaで `ollama run huihui_ai/Qwen4-abliterated`。特定の量子化タグを選ぶ場合は、Ollama配布ページのタグ一覧を参照。

## 変更履歴

- 2026-12-26: 初回登録
