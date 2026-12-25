---
name: "Khazix Skills"
genre: "coding-agent"
url: "https://github.com/KKKKhazix/khazix-skills"
repo: "KKKKhazix/khazix-skills"
license: "MIT"
stars: 24672
language: "Python"
created: "2026-04-06"
updated: "2026-12-09"
forks: 2545
open_issues: 25
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 21
size_kb: 521
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・互換性・実機テストに関する説明はリポジトリ作者の記述であり、独立検証ではない。リポジトリ全体の機能詳細はREADMEの後半が入力に含まれていないため未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yuqiongxi/status/2133185386234982755"]
fetched_at: "2026-12-25T20:49:08.029608+00:00"
---

# Khazix Skills

## 出来ること

- Claude Code、CodexなどAgent Skills標準対応エージェントに導入できる、7種の構造化スキルを収録。READMEでは、複数AIツールを呼び分けて協業する agent-cast、曖昧な依頼を目標タスク書にする leader、ディスク分析を行う storage-analyzer、文書やエージェント記憶を整える neat-freak などを紹介している。作者は40以上の標準対応エージェントで利用可能と説明している。

## 目的・背景

- 作者は、自身が日常利用している作業方法を、エージェントが読み込める再利用可能なスキルとして整理・公開したと説明している。

## 依存関係

- READMEによると agent-cast は Python 3.9以上で、外部依存なし。協業相手として呼び出すCLIツールは別途インストールとログインが必要。各スキル全体の依存関係は、入力されたREADME範囲では確認できない。

## 実行条件

- README記載の手順では、対象スキルのフォルダー全体をエージェントのスキルディレクトリへ置くか、対応エージェントからGitHubのスキルディレクトリを指定して導入する。スクリプトや参考資料も含めてフォルダー全体を配置するよう案内されている。agent-cast は macOS、Windows、Linux対応と作者が記載。OS別の条件は各スキルで異なり得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Code、CodexなどAgent Skills標準対応エージェントで、`https://github.com/KKKKhazix/khazix-skills/tree/main/<skill-name>` を指定して対象スキルの導入を依頼する。2. 手動の場合は対象スキルのフォルダー全体をエージェントが読むスキルディレクトリへ配置する。3. agent-cast は Python 3.9以上が必要で、呼び出すCLIツールを事前にインストールしログインする。

## 変更履歴

- 2026-12-25: 初回登録
