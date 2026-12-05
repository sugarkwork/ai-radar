---
name: "wllama"
genre: "model-serving"
url: "https://github.com/ngxson/wllama"
repo: "ngxson/wllama"
license: "MIT"
stars: 1416
language: "TypeScript"
created: "2024-03-13"
updated: "2026-11-23"
forks: 142
open_issues: 49
commits_30d: 59
commit_cadence: "daily"
commits_90d: 70
size_kb: 59963
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2119943880376238390"]
fetched_at: "2026-11-26T08:19:10.404706+00:00"
---

# wllama

> 出典の確認日時: 2026-11-26 08:18 UTC ～ 2026-11-26 08:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- llama.cppのWebAssemblyバインディングとして、ブラウザー内でGGUFモデルを推論できます。READMEはOpenAI互換API、WebGPUとCPUの併用、画像・音声・動画入力、音声合成・文字起こし・リアルタイム音声、ツール呼び出し、埋め込み、投機的デコード、LoRAアダプターを機能として挙げています。

## 目的・背景

- バックエンドやGPUを必須とせず、WebAssembly SIMDを使ってブラウザー上でllama.cppを動かすためのバインディングです。WebGPUにも対応します。

## 依存関係

- READMEは「No runtime dependency」と説明しています。モデルと音声機能には対応したGGUFモデルが必要で、音声APIでは音声対応モデルとmmprojファイルが必要です。

## 実行条件

- npmパッケージをReact TypeScriptプロジェクトに導入する手順は `npm i @wllama/wllama` です。マルチスレッドを有効にするには `Cross-Origin-Embedder-Policy` と `Cross-Origin-Opener-Policy` ヘッダーが必要です。シングルスレッドでは、WASMインスタンスのメモリに収まらないモデルは読み込みに失敗するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm i @wllama/wllama` で導入し、`import { Wllama } from '@wllama/wllama'` で読み込みます。モデル読み込みやチャット補完の完全な例はREADMEが示す `examples/main/overlay/src/lib/wllama/wllama-server.ts` と `routes.ts` を参照してください。

## 変更履歴

- 2026-12-05: 初回登録
