---
name: "OfferHunter"
genre: "coding-agent"
url: "https://github.com/LofiSu/OfferHunter"
repo: "LofiSu/OfferHunter"
license: "MIT"
stars: 225
language: "TeX"
created: "2026-11-18"
updated: "2026-11-27"
forks: 18
open_issues: 0
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 5815
archived: false
flags: ["unverified"]
risk_notes: "機能や効果はREADMEの説明に基づく。実際の利用結果や再現性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132075687397728398"]
fetched_at: "2026-12-27T02:36:45.633512+00:00"
---

# OfferHunter

## 出来ること

- プロジェクトメモや既存の履歴書をもとに、履歴書の新規作成、項目順の調整、求人票に合わせたプロジェクト経験の改稿を支援するスキル。READMEは中国語、英語、二言語の履歴書に対応すると説明している。STAR法で各経験を背景・本人の役割・行動・結果に分けて整理できる。HTMLテンプレートはブラウザーの印刷機能からA4 PDFに出力でき、LaTeXテンプレートはXeLaTeXでコンパイルする手順が示されている。

## 目的・背景

- 実際の経験と成果に基づいて、面接で説明・確認できる履歴書を書くためのオープンソースの履歴書作成スキル。READMEでは、チームの成果と本人の担当を分け、未確認の事実は履歴書本文に含めない方針を案内している。

## 依存関係

- READMEに記載された導入先はClaude Code、Codex、Grok CLI。ウェブ版のChatGPT、Claude、GrokではSKILL.mdをアップロードまたは貼り付けて使う手順がある。各サービスの利用条件や追加依存関係はREADMEに記載されていない。

## 実行条件

- リポジトリをクローンし、利用するクライアントに応じてresume-engineeringディレクトリを所定のスキル用ディレクトリへコピーする。ウェブ版ではSKILL.mdと履歴書またはプロジェクトメモを提示する。HTMLテンプレートはブラウザーで開いて編集し、PDF出力には印刷メニューを使う。LaTeXテンプレートのコンパイルにはXeLaTeXを使う。

対応言語: 履歴書の出力として中国語、英語、二言語稿に対応するとREADMEが説明。二言語稿の組み合わせは特定されていない。（出典: https://github.com/LofiSu/OfferHunter）
日本語対応: READMEに明示された履歴書の対応言語は中国語、英語、二言語稿。日本語対応の記載はなく、対応可否は不明。（出典: https://github.com/LofiSu/OfferHunter）

## 最短手順

- 1. `git clone https://github.com/LofiSu/OfferHunter.git` で取得する。2. Claude Codeなら`.claude/skills`、Codexなら`.agents/skills`、Grok CLIなら`.grok/skills`に`skills/resume-engineering`をコピーする。3. 新しい会話で`resume-engineering`の利用を指示し、履歴書またはプロジェクトメモを渡す。求人に合わせる場合は求人票も渡す。ウェブ版ではSKILL.mdをアップロードまたは貼り付けて資料を添える。

## 変更履歴

- 2026-12-27: 初回登録
