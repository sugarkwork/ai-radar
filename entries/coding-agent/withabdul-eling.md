---
name: "eling"
genre: "coding-agent"
url: "https://github.com/withabdul/eling"
repo: "withabdul/eling"
license: "Apache-2.0"
stars: 76
language: "Rust"
created: "2026-12-06"
updated: "2026-12-25"
forks: 4
open_issues: 0
commits_30d: 98
commit_cadence: "daily"
commits_90d: 98
size_kb: 1976
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマーク値や機能・効果の主張は作者の記載であり、独立した実機検証として確認したものではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TheArthiAI/status/2130599747887231136"]
fetched_at: "2026-12-28T16:02:59.867429+00:00"
---

# eling

## 出来ること

- READMEによると、elingは会話やコマンド結果をローカルSQLiteデータベースに保存し、後続セッションで関連する記憶を検索してエージェントのコンテキストへ戻すツール。ルールや好みの保存、検索、確認・編集・削除、複数エージェント間での共有を機能として挙げている。対応エージェントとしてAntigravity、Codex CLI、Cursor、OpenCode、Hermes Agentを記載。

## 目的・背景

- 作者は、セッション終了後にエージェントが文脈を忘れる問題に対し、過去のルール、決定、会話をローカルに保持し、必要な箇所を再提示する目的を説明している。

## 依存関係

- READMEの導入手順は配布済みバイナリのインストールを案内し、Rust 1.85+のバッジを掲載している。利用時に外部AIモデル呼び出しは不要と作者が説明。追加の依存関係は提示されたREADME本文からは確認できない。

## 実行条件

- READMEはmacOS/Linux向けシェルインストーラーとWindows PowerShell向けインストーラーを案内し、`~/.eling/bin/`への配置とPATH追加を説明している。Codex CLIなどのエージェント連携には別途integration設定が必要。

対応言語: チャットで記憶指示として使える自然言語はREADMEで英語とインドネシア語を例示。その他の機能での自然言語対応範囲は不明。（出典: https://github.com/withabdul/eling）
日本語対応: 記憶指示フレーズとしてREADMEが明示するのは英語とインドネシア語。日本語対応の記載は提示READMEに見当たらず、対応可否は不明。（出典: https://github.com/withabdul/eling）

## 最短手順

- README記載の手順: macOS/Linuxでは `curl -fsSL https://raw.githubusercontent.com/withabdul/eling/main/install.sh | sh`、Windowsでは `irm https://raw.githubusercontent.com/withabdul/eling/main/install.ps1 | iex` でインストールし、新しいターミナルで `eling --version` を確認。続けて `eling integrations install codex`（または対応エージェント名）を実行し、`npx skills@latest add withabdul/eling` でスキルを導入、エージェントを再起動する。Codex CLIでは `/hooks` を開いてEling hooksを承認する手順も記載されている。

## 変更履歴

- 2026-12-28: 初回登録
