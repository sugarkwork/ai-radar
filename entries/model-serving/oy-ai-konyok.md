---
name: "konyok"
genre: "model-serving"
url: "https://github.com/oy-ai/konyok"
repo: "oy-ai/konyok"
license: "Apache-2.0"
stars: 334
language: "Rust"
created: "2026-12-22"
updated: "2026-12-27"
forks: 1
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 17631
archived: false
flags: ["unverified"]
risk_notes: "対応プラットフォームはmacOS 15以降のApple siliconに限定される。READMEではWindows/Linuxビルドをexperimental、CUDAを動作不安定、Vulkanを開発中としている。日本語入出力の対応可否はREADMEに明記されていない。ベンチマークの再現性・独立検証は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137386500585292129"]
fetched_at: "2026-12-28T06:11:43.343573+00:00"
---

# konyok

## 出来ること

- ローカルでLLMを動かすRust製サーバー。READMEはチャット、補完、埋め込み、ストリーミング、JSON Schemaを備えたOpenAI互換API、複数リクエスト処理、プロンプトキャッシュ、MTPドラフト、Hugging Face・Ollama・URLからのモデル取得、GGUF・safetensors読み込み、LoRAファインチューニングを機能として挙げている。Qwen4、Qwen3.x、Gemma 4、Bonsai、Doryを実行対象として記載。ツール呼び出しは一部モデルのみで、画像機能は実験段階。

## 目的・背景

- 作者は、Apple Silicon Mac向けのローカルLLMエンジンとして説明している。README掲載の性能比較は作者によるM5 Ultra上の測定報告で、条件によってはllama.cppより遅く、メモリ使用量も多いと記載されている。

## 依存関係

- ビルドにはXcode command-line toolsとRustが必要。READMEの実行例ではインストールスクリプトを使う方法と、`cargo build --release -p konyok --features metal-native`でビルドする方法が示されている。

## 実行条件

- READMEがサポート対象としているのはApple silicon搭載MacとmacOS 15以降。Windows/Linuxのビルドはexperimental、Vulkanは開発中、CUDAは動作が限定的とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順: `curl -fsSL https://oy-ai.dev/install.sh | sh`でインストールし、`~/.local/bin/konyok serve hf:Qwen/Qwen3-0.6B-GGUF:Q8_0`を実行する。モデルを取得し、GPUを選択して`127.0.0.1:8080`で待ち受ける。READMEによればインストールスクリプトは署名を確認し、ホームフォルダにインストールしてsudoを要求しない。

## 変更履歴

- 2026-12-28: 初回登録
