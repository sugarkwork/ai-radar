---
name: "Hugging Face Tokenizers"
genre: "model-serving"
url: "https://github.com/huggingface/tokenizers"
flags: ["unverified"]
risk_notes: "投稿のM4 Maxでの倍率とTransformers対応状況は添付READMEでは確認できないため掲載しない。READMEはv1.0.0に0.23の全機能が未実装と明記している。"
repo: "huggingface/tokenizers"
stars: 11451
forks: 1337
open_issues: 255
size_kb: 26772
language: "Rust"
created: "2019-11-01"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 69
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2133525826176258549"]
fetched_at: "2026-12-25T05:18:15.218476+00:00"
---

# Hugging Face Tokenizers

## 出来ること

- Tokenizerでtokenizer.jsonの設定を読み込み、compile()でCompiledTokenizerを構築する。encode、tokenize、decodeでテキストとトークンを変換できる。Rustの参照実装とPython、Node.js、WebAssemblyのバインディングを提供する。

## 目的・背景

- LLMの入力・出力をトークン化する処理を実装するライブラリ。READMEによると、Unicode分類や前処理などの一部にCPU向けのベクトル化実装を用い、SIMDがない環境向けの移植可能な経路も備える。推論処理と学習処理を別クレートに分けている。

## 依存関係

- Pythonではtokenizersパッケージを導入する。Rustではtokenizersクレートを使用できる。READMEによるとRustでHubから取得するにはhttp機能の有効化が必要で、学習にはtk-trainを直接使用する。

## 実行条件

- SIMDは必須ではない。aarch64ではNEON、x86_64では実行時のCPU機能検出を利用する。wasm32でSIMDを使うにはsimd128が必要。v1.0.0には0.23の全機能が揃っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pip install tokenizersで導入する。Pythonでfrom tokenizers import Tokenizerを実行し、Tokenizer.from_file(path)またはTokenizer.from_pretrained(...)で設定を読む。tokenizer.compile()で得たオブジェクトのencode("Hello")やdecode([15339, 1917])を使う。

## 変更履歴

- 2026-12-25: 初回登録
