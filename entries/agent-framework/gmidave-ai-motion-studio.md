---
name: "AI Motion Studio"
genre: "agent-framework"
url: "https://github.com/gmidave/ai-motion-studio"
repo: "gmidave/ai-motion-studio"
license: "unknown"
stars: 251
language: "Shell"
created: "2026-12-17"
updated: "2026-12-17"
forks: 33
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 33
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Yarad_ai/status/2134756370985472099"]
fetched_at: "2026-12-21T03:42:57.693169+00:00"
---

# AI Motion Studio

## 出来ること

- READMEは、Codex・Claude Code・Cursor向けのエージェント振り分け設定、6つのスキル、プロファイル別インストーラー、スターターテンプレート、制作パイプラインのスクリプト、Blender MCP設定例を提供すると説明している。38件のツールを一括で同梱せず、用途に応じて選ぶ構成としている。

## 目的・背景

- READMEによると、複数言語・依存関係・ライセンスが異なる38件のリポジトリを一つに同梱する代わりに、コーディングエージェントから使うための設定と導入手順をまとめている。

## 依存関係

- READMEは、ツール群にNode、Python、C/C++、Rust、Electron、CUDAなどの構成が含まれると説明している。個々のプロファイルで必要になる依存関係はツールにより異なる。

## 実行条件

- READMEのプロファイル表では、core・motion・editingはCPU、3dはCPU（レンダリングにはBlender）、ai-3dはNVIDIA GPU（CUDA）、ai-videoはNVIDIA GPU（Wan2.2に12–24GB以上のVRAM）を目安としている。これはREADME記載の条件であり、実機での適合性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のQuickstart: `git clone https://github.com/gmidave/ai-motion-studio.git`、`cd ai-motion-studio`、`./setup/install.sh --check`で既存環境を確認し、`./setup/install.sh core`でcoreプロファイルを実行する。その後、Codex・Claude Code・Cursorからこのリポジトリを参照させる。READMEはcoreをHyperFrames、Remotion、FFmpegの基本構成として案内している。

## 変更履歴

- 2026-12-21: 初回登録
