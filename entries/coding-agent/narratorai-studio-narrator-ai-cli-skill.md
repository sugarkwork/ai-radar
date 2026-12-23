---
name: "Narrator AI CLI Skill"
genre: "coding-agent"
url: "https://github.com/NarratorAI-Studio/narrator-ai-cli-skill"
repo: "NarratorAI-Studio/narrator-ai-cli-skill"
license: "MIT"
stars: 3527
language: "unknown"
created: "2026-03-19"
updated: "2026-07-05"
forks: 465
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 88
archived: false
flags: ["unverified"]
risk_notes: "作者は複数プラットフォームでの動作を「Verified」と記載しているが、ここでは独立した動作確認をしていない。APIキーの取得条件や料金、API利用上限はREADMEに記載がなく不明。README記載の機能・リソース数・対応状況は作者の説明。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Chenfacai0/status/2135574364942918140"]
fetched_at: "2026-12-23T07:17:17.221414+00:00"
---

# Narrator AI CLI Skill

## 出来ること

- AIエージェントにこのスキルを導入し、別途インストールした narrator-ai-cli を使って映画ナレーション動画を作成するための手順と参照情報を提供する。READMEは、スクリプト作成、素材選択、動画合成までのパイプライン、音声合成・音声クローン、エラー処理や費用見積もりの手順を説明している。映画約100本、BGM 146曲、音声63種、テンプレート90種以上という数はREADMEでの作者の説明。

## 目的・背景

- READMEによると、本リポジトリはAIエージェントが narrator-ai-cli を使う方法を教える機械可読スキルで、CLI本体とは別に導入する。CLIは単独で手動利用できる一方、スキル単体ではCLIが必要と説明されている。

## 依存関係

- README記載の要件は narrator-ai-cli v1.0.0以上、Python 3.10以上、typer、httpx[socks]、httpx-sse、pyyaml、rich、およびAPIキー。スキルは SKILL.md と references/ ディレクトリの両方が必要とされる。

## 実行条件

- READMEの手順では、CLIをpipでGitHubからインストールし、narrator-ai-cli config set app_key <your_app_key> でキーを設定する。キーの取得先は作者への連絡とされている。OpenClaw、Windsurf / Claude Code、Cursorなどの配置例が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install "narrator-ai-cli @ git+https://github.com/NarratorAI-Studio/narrator-ai-cli.git"` でCLIをインストールする。2. `narrator-ai-cli config set app_key <your_app_key>` でAPIキーを設定する。3. 本リポジトリをエージェントのスキル用ディレクトリへcloneする（例：OpenClawは `~/.openclaw/skills/narrator-ai-cli`、Cursorはプロジェクト内の `.cursor/rules/narrator-ai-cli`）。SKILL.md と references/ の構成を保つ。4. エージェントに映画ナレーション動画の作成を依頼する。これらはREADMEに掲載された手順であり、実用・再現性は独立確認していない。

## 変更履歴

- 2026-12-23: 初回登録
