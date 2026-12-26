---
name: "ICM Architect"
genre: "agent-framework"
url: "https://github.com/RinDig/icm-architect"
repo: "RinDig/icm-architect"
license: "MIT"
stars: 15541
language: "Python"
created: "2026-07-18"
updated: "2026-10-24"
forks: 1313
open_issues: 45
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 91
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/Chenfacai0/status/2133091252937834768"]
fetched_at: "2026-12-26T04:30:19.178240+00:00"
---

# ICM Architect

## 出来ること

- READMEによると、Buildモードは作業の説明から段階・チェック項目などを抽出してワークスペースを構成し、Restructureモードは既存フォルダーを監査して移行案を提示し、承認後に移行・検証する。番号付きの手順、同形ファイルのフォルダー、下位項目を指すカタログを基本要素とし、Pipeline、Record library、Knowledge bundle、Context map、System mapなどの形式を組み合わせる。各ステップにチェックを置き、ファイルだけから状態を把握できるかをwalk testで検証すると説明されている。

## 目的・背景

- READMEは、オーケストレーション用コードの代わりにフォルダー構造で順序とコンテキスト範囲を表し、Markdownファイルで状態を保持する設計を説明している。README上の説明では、エージェントが必要なファイルを適切な時点で読むことで複数エージェント用フレームワークの役割を担い、人もフォルダーから状態を確認できる。

## 依存関係

- READMEによると、生成されるワークスペースはプレーンなフォルダーとMarkdownで構成され、特定ベンダーに依存しない。任意の補助スクリプトは標準ライブラリーのみを使うPython 3で、シェルを使えないエージェントは省略できる。

## 実行条件

- READMEでは、Agent Skills形式のSKILL.mdを読み取れるエージェントでの利用を案内している。Codex、Gemini CLI、Hermes Agent、Claude Code、Cursor、GitHub Copilotなどの配置先が記載されている。補助スクリプトの実行にはPython 3が必要だが、スクリプト自体は任意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall手順では、フォルダー名をicm-architectのまま保ち、利用するエージェントのskillsフォルダーへ配置する。Codexでは ~/.agents/skills/ またはリポジトリー内の .agents/skills/ が案内されている。配置後、エージェントに「ICM this」「structure this for agents」などと依頼する。

## 変更履歴

- 2026-12-26: 初回登録
