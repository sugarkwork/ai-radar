---
name: "cadence-noca-adapter"
genre: "mcp-server"
url: "https://github.com/happypeepo/cadence-noca-adapter"
repo: "happypeepo/cadence-noca-adapter"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEではmacOS Apple SiliconのCadence 0.3.0をテスト済みとしている。Linux / Windows x64向けのCadence 0.2.2 portable buildはエンドツーエンド未テスト。README記載の音声認識ウェイトはPolyForm Noncommercial 1.0.0で、商用利用条件の詳細は添付資料から確認できない。"
stars: 0
forks: 0
open_issues: 0
size_kb: 312
language: "Python"
created: "2026-12-21"
updated: "2026-12-22"
archived: false
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136078724961275948"]
fetched_at: "2026-12-24T19:05:44.156869+00:00"
---

# cadence-noca-adapter

## 出来ること

- READMEによると、NOCA向けにローカルASR、HTTP/SSE転写サービス、stdio MCPサーバー、Python SDKを提供する。MCP経由で公開するツールはvoice_listenとvoice_confirmの2つ。音声認識とマイク取得はオペレーターのホスト上で動作し、HTTP/SSEはループバック以外のホストを拒否すると説明されている。

## 目的・背景

- READMEは、マイクアクセスと音声処理をNOCAのOpenShell sandboxや対象VMの外に置く構成を示している。音声による確認はapprove / confirm / yes、またはdeny / reject / no / cancelの完全一致を受け付け、曖昧な応答やタイムアウトでは自動承認しないと説明されている。これらはREADMEの記述であり、独立した実機検証結果ではない。

## 依存関係

- READMEに記載された要件はuv、NVIDIA noca CLI、音声エンジンのCadence。Silero-ONNXによる任意のVADフックにはonnxruntimeが必要。README記載のnano-q3-mlxおよびnano-q3-gguf音声認識ウェイトはPolyForm Noncommercial 1.0.0とされている。

## 実行条件

- READMEでは、macOS Apple SiliconはCadence 0.3.0を/Applicationsに配置する構成でテスト済み。Linux / Windows x64はCadence 0.2.2のQ3 portable buildとcadence-gguf-hostを使う手順が示されているが、エンドツーエンドでは未テスト。音声認識ウェイトはダウンロード時に固定SHA-256値で検証すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、uvとnoca CLI、Cadenceを用意し、`uv tool install git+https://github.com/happypeepo/cadence-noca-adapter.git`を実行した後、`noca-voice init`、`noca-voice test-mic`を実行する。READMEでは、initがモデルキャッシュの作成、ウェイト取得とSHA-256検証、マイクとCadenceの確認、NOCA sandbox検出、MCPサーバー登録、sandbox同期、同梱skillのアップロードを行うとしている。

## 変更履歴

- 2026-12-24: 初回登録
