---
name: "Papilot"
genre: "coding-agent"
url: "https://github.com/PapilotAI/papilot"
repo: "PapilotAI/papilot"
license: "MIT"
stars: 593
language: "TypeScript"
created: "2026-10-26"
updated: "2026-12-25"
forks: 42
open_issues: 23
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 191584
archived: false
flags: ["unverified"]
risk_notes: "機能説明は公式READMEの記載に基づき、独立した実機検証は未実施。README本文が途中で切れているため、依存関係・必要な実行条件の詳細は確認できていない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133177629427810521"]
fetched_at: "2026-12-25T21:38:42.317128+00:00"
---

# Papilot

## 出来ること

- PDFまたはレンダリング済みページ上で文章を選択し、数式や図を囲って変更内容を指示できる。READMEによると、エージェントには該当箇所のソース行が渡され、変更はPDF上の組版前後で確認して承認・却下・コメントできる。READMEはOverleafとの双方向ライブ同期、各タスクをGit worktreeで分離して承認済み変更を記録する機能、Tailscale経由でスマートフォンやタブレットからレビューする方法も紹介している。これらは公式READMEの機能説明であり、個別環境での動作を独立検証した結果ではない。

## 目的・背景

- LaTeXのソースを直接編集せず、PDF上で論文の修正箇所を示してAIエージェントに作業を依頼し、組版結果を見ながら変更をレビューするエディターとして紹介されている。READMEには論文・学位論文・学会や雑誌向けなどのテンプレートを選べるPapilot Universeも記載されている。

## 依存関係

- README抜粋で確認できるのは、変更作業に接続済みのエージェントを選択する設計で、CodexやClaudeなど複数エージェントの例が示されている。具体的な依存パッケージや必要バージョンは、提供されたREADME本文の範囲では確認できない。

## 実行条件

- READMEはmacOS（Apple siliconおよびIntel）、Windows x64、Linux向けの配布形態を案内している。スマートフォンやタブレットからのリモートレビューはTailscale経由の案内がある。詳しいシステム要件や実行時の前提条件は、提供されたREADME本文の範囲では確認できない。

対応言語: READMEは英語・簡体字中国語・繁体字中国語・日本語・韓国語・ドイツ語・フランス語・スペイン語・ポルトガル語・イタリア語・スウェーデン語版を案内している。これはREADMEの翻訳言語であり、AI機能の入力・出力対応言語は確認できない。（出典: https://github.com/PapilotAI/papilot）
日本語対応: READMEの日本語翻訳版が存在することは確認できる。AI機能の日本語入力・出力対応は提供資料から確認できない。（出典: https://github.com/PapilotAI/papilot）

## 最短手順

- 公式READMEに記載された概要手順は、対応OS向けのPapilotを入手し、LaTeX文書を開き、PDF上で文章を選択するか数式・図を囲んで変更指示を書くこと。エージェントの作業後、PDF上の組版前後を確認して変更を承認・却下・コメントする。詳細なインストール手順はREADME内のガイドへの案内があるが、提供された本文範囲では確認できない。

## 変更履歴

- 2026-12-25: 初回登録
