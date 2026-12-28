---
name: "memory-kernel-kit"
genre: "coding-agent"
url: "https://github.com/jasonfly075/memory-kernel-kit"
repo: "jasonfly075/memory-kernel-kit"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 51
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する機能や効果は独立に検証していない。複数エージェントがポインタに従うか、運用時の効果・再現性は未確認。READMEは英語と中国語の文書へのリンクを示すが、本文の後半は入力に含まれていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137158502749798818"]
fetched_at: "2026-12-28T02:42:53.816807+00:00"
---

# memory-kernel-kit

## 出来ること

- READMEによると、ローカルのGit管理Markdownを複数のAIコーディングエージェントで共有する記憶の正本として扱い、Claude Code、Codex CLI、Gemini/Antigravity、Cursor向けに最大8192バイトのポインタを生成する。`mk propose`は記憶候補を`inbox/pending/`に置き、秘密情報検査、証拠アンカー、重複検査、`[user-locked]`との競合保留を行う。`mk review`で監査・承認・却下し、`mk search`、`mk doctor`、`mk backup`も提供すると説明されている。READMEはプロンプトキャッシュの維持や記憶汚染の抑制を効果として主張するが、独立した効果測定はない。

## 目的・背景

- READMEは、複数のAIクライアントが別々の記憶を持つことで生じる不整合や、未確認情報の記憶への混入を課題として挙げる。単一のGit + Markdownリポジトリ、候補のステージング、証拠アンカー、人による承認で管理する設計を示している。

## 依存関係

- READMEには、Python 3.9以上、実行時の第三者依存なしと記載されている。Quickstartでは`pip install -e . --no-build-isolation`も案内されている。

## 実行条件

- READMEのQuickstartはGitでリポジトリを取得し、Python 3.9以上の環境で実行する手順を示す。インストール後は`mk`コマンド、または`PYTHONPATH=src python3 -m memory_kernel_kit`で実行する。READMEに示されたCLI操作は実行確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`git clone https://github.com/jasonfly075/memory-kernel-kit.git`で取得し、`cd memory-kernel-kit`、`pip install -e . --no-build-isolation`でインストールする。付属例に対して`PYTHONPATH=src python3 -m memory_kernel_kit doctor --kernel examples/alex-rivera`を実行し、`review --audit`、`list`、`search "MSRV"`を続ける。新規作成は`mk init ~/my-memory-kernel --persona "Alex Rivera"`と案内されている。

## 変更履歴

- 2026-12-28: 初回登録
