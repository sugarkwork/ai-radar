---
name: "DYZ MedPaper"
genre: "agent-framework"
url: "https://github.com/duyunzhoudyz/dyz-med-paper-skills"
flags: ["unverified"]
risk_notes: "READMEのバッジはPolyForm Noncommercial License 1.0.0を掲げていますが、取得済みの資料ではライセンス本文を確認できず、GitHub APIのライセンス値もunknownです。利用条件の詳細は要確認です。 GitHub APIでライセンスを確認できていません。"
repo: "duyunzhoudyz/dyz-med-paper-skills"
stars: 376
forks: 4
open_issues: 0
size_kb: 5079
language: "Python"
created: "2026-11-01"
updated: "2026-11-22"
archived: false
license: "unknown"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Ryrenz/status/2119703039091077453"]
fetched_at: "2026-11-23T22:20:50.481946+00:00"
---

# DYZ MedPaper

> 出典の確認日時: 2026-11-23 22:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 医学研究の選題、PubMed文献検索、統計結果の解釈、論文の中英執筆・翻訳、导师や査読者の指摘に基づく修正、投稿準備を支援する32のAgent Skillsを提供します。READMEは、合成教学例を実利用者のフィードバックや出版済み論文ではないと説明しています。

## 目的・背景

- 中国の医師・医学系大学院生の研究作業を想定し、手元の症例データや課題から、研究問題の整理、文献・原稿作成、导师や査読者のコメントへの対応までを支援するワークフローです。READMEによると、研究計画の確認や必要資料の補完を含み、論文全体が一度の呼び出しで完成するものではありません。

## 依存関係

- Agent Skillsに対応し、スキルディレクトリ全体を読み込めるホストエージェントが必要です。スクリプト、文献検索、ファイル処理を使う場合は、それぞれのツールも必要です。ローカルのインストールとチェックにはPython 3.10以上を使用します。

## 実行条件

- READMEはClaude Code、Codex、およびCursor、Copilot、Gemini CLIなどへの導入例を示しています。ディレクトリ規格への互換性は全ホストでの動作検証を意味しないと説明しています。モデルサービスが会話中の内容を受信する場合があるため、患者を特定できる情報や未承認の資料を入力しないよう案内しています。

対応言語: 中文でのコミュニケーションと中国語・英語の論文執筆をREADMEが説明しています。文献検索では中英文の情報源を扱う例があります。対応言語の完全な一覧や、機能別の言語・モデル条件は確認できません。（出典: https://github.com/duyunzhoudyz/dyz-med-paper-skills）
日本語対応: 日本語での入力・出力への対応はREADMEに明記されていません。対応の有無は不明です。（出典: https://github.com/duyunzhoudyz/dyz-med-paper-skills）

## 最短手順

- リポジトリをZIPで取得して展開するか、Gitでcloneし、プロジェクトディレクトリでインストーラーを実行します。README記載のCodex向けコマンドは `python scripts/install_codex.py`、確認は `python scripts/install_codex.py --check` です。Windows/macOS用のインストーラーやClaude Code向けプラグイン導入方法もREADMEにあります。

## 変更履歴

- 2026-12-05: 初回登録
