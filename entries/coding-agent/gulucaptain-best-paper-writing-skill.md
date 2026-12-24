---
name: "Best-Paper-Writing-Skill"
genre: "coding-agent"
url: "https://github.com/gulucaptain/Best-Paper-Writing-Skill"
repo: "gulucaptain/Best-Paper-Writing-Skill"
license: "unknown"
stars: 1978
language: "TeX"
created: "2026-10-28"
updated: "2026-11-26"
forks: 109
open_issues: 6
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 8
size_kb: 19945
archived: false
flags: ["unverified"]
risk_notes: "READMEの評価値（エラー・警告数や文体指標）は作者の報告で、独立した再現確認はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Manorgw/status/2135685346134466994"]
fetched_at: "2026-12-24T04:35:08.852136+00:00"
---

# Best-Paper-Writing-Skill

## 出来ること

- 研究内容を入力して、タイトル、abstract、introduction、method、experimentsの草稿を作成するためのAgent Skillです。論文タイプに応じた論証の組み立て、図の計画とTikZによる模式図・手法概要図、LaTeXテンプレートへの出力に対応するとREADMEに記載されています。原稿用チェッカーは定型表現、文体指標、図のキャプションや参照などを確認します。数値・引用・結果図など入力にない情報はTODOとして残す設計だとREADMEは説明しています。

## 目的・背景

- READMEは、AI草稿が背景説明に長く費やし、貢献の説明が曖昧になりがちな課題に対し、CVPR・ICCV・NeurIPSの受賞論文60本から論文の説明構造を抽出してSkillにしたと説明しています。この由来と効果はリポジトリ作者の記述です。

## 依存関係

- READMEによると、単独利用できる原稿チェッカーはPython 3のみで依存パッケージ不要です。エージェントSkill本体の依存関係はREADME記載範囲では確認できません。

## 実行条件

- READMEにはClaude Code、Codex、Geminiなどのエージェントでの利用方法が記載されています。インストール例は `./install.sh claude` または `./install.sh codex`。既存原稿のチェックはPython 3で各スクリプトを実行します。OS別の対応条件はREADME記載範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、リポジトリをcloneし、ディレクトリに移動して `./install.sh claude`（Codexは `./install.sh codex`）を実行し、エージェントにBest-Paper-Writing-Skillを使って入力した研究内容から必要な節を書くよう依頼することです。既存abstractから始める場合は、Skillにabstractを渡して不足情報の確認と修正案を求めます。

## 変更履歴

- 2026-12-24: 初回登録
