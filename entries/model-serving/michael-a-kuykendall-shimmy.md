---
name: "Shimmy"
genre: "model-serving"
url: "https://github.com/Michael-A-Kuykendall/shimmy"
repo: "Michael-A-Kuykendall/shimmy"
license: "Apache-2.0"
stars: 6036
language: "Rust"
created: "2025-08-28"
updated: "2026-11-12"
forks: 590
open_issues: 9
commits_30d: 72
commit_cadence: "daily"
commits_90d: 85
size_kb: 755984
archived: false
flags: ["unverified"]
risk_notes: "日本語を含む利用者向け自然言語の対応範囲はREADMEで確認できない。対応言語として列挙されている英語・簡体字中国語・繁体字中国語はREADMEの翻訳言語であり、モデル機能の対応言語を示すものではない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120181185590477002"]
fetched_at: "2026-11-30T00:13:00.357557+00:00"
---

# Shimmy

## 出来ること

- GGUFモデルをローカルで実行する推論サーバー兼CLI。選択されたOpenAI互換のモデル一覧、JSON形式のチャット・テキスト補完、チャット専用SSEを提供する。README記載の検証範囲は選定されたQwen3-0.6B/Qwen3-1.7B、Llama 3.2 3B Q4_K_Mなどに限定され、全モデル系列の対応を保証しない。Gemma2、MoE、MLA、recurrent、state-space、multimodalの実行機能は有効化されていない。

## 目的・背景

- READMEはShimmyをローカル推論基盤として説明し、Rust/WGSLアプリケーションとして紹介している。ローカルGPU推論を掲げるが、全環境での速度・メモリ・起動時間・決定性は保証していない。

## 依存関係

- README記載の既定依存ライセンス構成はShimmy → Airframe → libfse。ShimmyはApache-2.0、Airframeとairframe-observeはMIT、ShimmyTokはMIT OR Apache-2.0。依存コンポーネントおよび第三者の通知と条件を確認するよう案内している。

## 実行条件

- READMEの手順ではRustツールチェーン、GPUドライバー、利用するGGUFモデルが必要。ローカルループバックはAPIキーなしで利用できる。非ループバックへのbindにはSHIMMY_API_KEY、ブラウザーoriginにはSHIMMY_ALLOWED_ORIGINSが必要。リモート利用時はTLSと適切なネットワークアクセス制御を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`cargo install shimmy --version 2.6.7 --locked`、`shimmy --version`、`shimmy --ctx 512 --kv-quant f32 serve --model-path /path/to/model.gguf --bind 127.0.0.1:11435`。パスは検証済みの許可済みfixtureに置き換える。READMEは2.6.7でAirframe 0.4.6を使用すると記載している。

## 変更履歴

- 2026-12-04: 初回登録
