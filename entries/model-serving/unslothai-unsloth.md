---
name: "Unsloth"
genre: "model-serving"
url: "https://github.com/unslothai/unsloth"
repo: "unslothai/unsloth"
license: "Apache-2.0"
stars: 79970
language: "Python"
created: "2023-11-29"
updated: "2026-11-22"
forks: 7441
open_issues: 573
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 738133
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・対応ハードウェアに関する説明は配布者の記載。実機での動作は確認していない。機能ごとの自然言語対応はREADMEから確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119582238400778436"]
fetched_at: "2026-11-22T15:53:43.614186+00:00"
---

# Unsloth

> 出典の確認日時: 2026-11-22 15:53 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 配布者のREADMEによると、Unsloth Desktop、Studio、CoreからLLM、拡散、音声、埋め込みなどのモデルを実行・学習できる。Claude CodeやCodexなどのエージェントとの連携、OpenAI互換APIでのモデル提供、LANやCloudflare経由のリモートアクセスも案内されている。

## 目的・背景

- ローカルモデルをデスクトップアプリやWeb UIで利用し、学習、エージェント連携、モデルのエクスポート・提供まで行うためのツール群として説明されている。

## 依存関係

- READMEにはWindows、Linux、WSL、macOSと、NVIDIA・AMD・Intel GPU、CPU、Vulkanバックエンドの対応が記載されている。実際に利用できる構成や個別モデルの要件はREADME抜粋だけでは特定できない。

## 実行条件

- 配布者はWindows、Linux、WSL、macOSでの利用を案内し、Docker、Homebrew、Winget、OS別インストーラーも示している。デスクトップアプリのHTTPポートは環境変数UNSLOTH_DESKTOP_PORTで設定でき、未設定時は8888、1024–65515の範囲を指定すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows向けStudio導入コマンドは `irm https://unsloth.ai/install.ps1 | iex`。管理対象PCでエンドポイント保護によりブロックされる場合の代替として `winget install --id UnslothAI.Unsloth -e` が案内されている。Unsloth Startの例は `unsloth start claude --model unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_XL`。

## 変更履歴

- 2026-12-05: 初回登録
