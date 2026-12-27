---
name: "Tarmac"
genre: "model-serving"
url: "https://github.com/gkgy/tarmac"
repo: "gkgy/tarmac"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1134
archived: false
flags: ["unverified"]
risk_notes: "投稿記載のpageins回数、生成速度、Prefill高速化などの実測値は、提示されたREADME本文では確認できない。性能値としては未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136861698653106332"]
fetched_at: "2026-12-27T04:50:04.597293+00:00"
---

# Tarmac

## 出来ること

- READMEによると、TarmacはApple Silicon Mac上で動作するローカル向けの統合ゲートウェイ兼MCP制御面。OpenAI互換APIや独自エンドポイントを通じたテキスト/VLM、画像、音声、動画、OCR等の受付、モデルのメモリ予算・優先度管理、Ollama・LM Studio・Hugging Face/MLX・GGUF・Splash・Strataのスキャン、18個のstdio MCPツールを説明している。これらはREADMEに記載された機能で、独立した実機検証はしていない。

## 目的・背景

- READMEは、複数のローカル推論エンジンによる統一メモリの競合、クライアントごとの接続先やモデル名の分散、キャッシュによる内蔵SSD圧迫を課題として挙げ、ローカルの統合制御面を提供すると説明している。

## 依存関係

- 配布DMGにはPython 3.12とゲートウェイ依存関係を同梱するとREADMEに記載。モデル推論はホストに導入済みのエンジンが担う。ソース実行・DMGビルドではuvやXcode Command Line Toolsを使う手順が掲載されている。

## 実行条件

- README記載の対象環境はApple Silicon Mac（M1〜M5）およびmacOS 14 Sonoma以降。DMGはオフラインインストーラーとして説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHub ReleasesからDMGとSHA256SUMS.txtを取得し、shasumで照合、DMGをマウントしてTarmac.appをApplicationsへ配置し、bootstrap.sh installを実行する流れ。続けて tarmac status --json、tarmac scan --json、tarmac onboard --dry-run --json で状態確認・スキャン・収録プレビューを行い、MCP接続には tarmac mcp を使う。ここでは手順の掲載を確認したもので、実行・動作確認はしていない。

## 変更履歴

- 2026-12-27: 初回登録
