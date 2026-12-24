---
name: "CCB (claude_codex_bridge)"
genre: "coding-agent"
url: "https://github.com/SeemSeam/claude_codex_bridge"
repo: "SeemSeam/claude_codex_bridge"
license: "unknown"
stars: 3654
language: "Python"
created: "2025-10-25"
updated: "2026-12-06"
forks: 350
open_issues: 106
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 54941
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得範囲では、各プロバイダーの個別の前提条件や、投稿にある「一画面で協調」の具体的な対応範囲までは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135631636108611659"]
fetched_at: "2026-12-24T05:16:53.723217+00:00"
---

# CCB (claude_codex_bridge)

## 出来ること

- 公式READMEは、Codex、Claude、GeminiなどのCLIエージェントを、利用者が見て操作できるワークフローで連携する軽量なマルチエージェントTUIと説明しています。複数のCLIプロバイダーを同時に実行するHub機能や、モバイルからのリモート操作機能も記載されています。

## 目的・背景

- 複雑なエージェント間連携を安定して扱い、複数のCLIエージェントを一つの作業環境から管理することを目的とする、とREADMEは説明しています。

## 依存関係

- npm管理のインストール方法として `npm install -g @seemseam/ccb@latest` が案内されています。プロバイダーごとの依存条件は取得したREADME範囲からは確認できません。

## 実行条件

- READMEにはLinux、macOS、WSL、Windows betaの記載があります。Windows betaはnative Windows x64、Python 3.10以降、WezTerm、Git Bash、Herdr 0.8.0以降が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmでインストール後、作業ディレクトリから `ccb` を実行します。README記載の例は `npm install -g @seemseam/ccb@latest`、続いて `ccb` です。

## 変更履歴

- 2026-12-24: 初回登録
