---
name: "Rapid-MLX"
genre: "model-serving"
url: "https://github.com/raullenchai/Rapid-MLX"
repo: "raullenchai/Rapid-MLX"
license: "Apache-2.0"
stars: 4300
language: "Python"
created: "2026-02-25"
updated: "2026-12-26"
forks: 448
open_issues: 25
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 135818
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rapidmlx/status/2124165676218945684"]
fetched_at: "2026-12-26T14:57:30.912318+00:00"
---

# Rapid-MLX

## 出来ること

- Apple Silicon Mac上でMLXを使ってLLMをローカル提供するサーバーです。CLIからモデルを起動し、コーディングエージェントやSDKアプリ、OpenAI互換・Anthropic互換クライアントから利用できます。READMEには連続バッチ処理、Radix prefix cache、OpenAIとAnthropic Messages API互換の記載があります。README記載のベンチマークでは特定モデル・Mac・設定で比較結果が示されていますが、単回実行などの条件があり、一般的な性能保証ではありません。

## 目的・背景

- コーディングエージェントで使うことを意識した、Apple Silicon向けローカルLLM推論サーバーとして説明されています。

## 依存関係

- READMEではMLXを推論エンジンとして挙げています。PythonからSDK例を使う場合は、OpenAI Python SDKまたはAnthropic Python SDKを別途インストールします。

## 実行条件

- READMEはApple Silicon Macを対象としており、pip経由の導入条件としてPython 3.12以上を記載しています。初回のモデル利用時にはモデルのダウンロードが発生する場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `curl -fsSL https://rapidmlx.com/install.sh | bash`。導入後、例として `rapid-mlx launch codex` または `rapid-mlx serve qwen3.5-4b-4bit --port 8000` で起動します。エージェント連携では利用するエージェントを別途インストールします。

## 変更履歴

- 2026-12-26: 初回登録
