---
name: "better-microcopy"
genre: "coding-agent"
url: "https://github.com/rileycx/better-microcopy"
repo: "rileycx/better-microcopy"
flags: ["unverified"]
risk_notes: "ベンチマーク結果はリポジトリ作者の報告であり、独立検証ではない。READMEは、編集後の画面を見た人の理解度が向上するかは未検証と明記している。"
stars: 374
forks: 11
open_issues: 0
size_kb: 685
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
license: "0BSD"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138828809658937400"]
fetched_at: "2027-01-01T18:51:23.526537+00:00"
---

# better-microcopy

## 出来ること

- コーディングエージェントに、UIの周辺文脈と各操作のコードを確認させ、ボタン文言やダイアログ、エラーメッセージを簡潔にしつつ判断に必要な情報を残すためのスキル。READMEでは、タイトルと操作部品だけを読んだ人が何を誤解しうるかを確認する手順を説明している。

## 目的・背景

- READMEによると、デスクトップWebとiOSの画面を各100件、Mobbinで調査し、似た画面でも状況に応じて必要な説明が異なる例から文案ルールとテストを作成した。作者のベンチマークでは、3モデルに同じ24件の英語タスクを実施し、スキルあり71/72、なし61/72の回答が基準を通過したと報告している。これは作者が記載した評価結果であり、独立実測や利用者の理解度評価ではない。

## 依存関係

- README記載の導入方法は `npx skills add rileycx/better-microcopy`。単一のMarkdownスキルファイルをエージェントのskillsディレクトリに置く方法、または指示文をチャットに貼り付ける方法も記載されている。

## 実行条件

- READMEの確認コマンドはリポジトリルートでPython 3.9以降を使用する。`benchmark/score.py` と `check.py` は保存済みの回答・判定を使い、READMEではオフラインで動作すると説明されている。スキル自体の対応エージェントや実行環境の詳細はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象プロジェクトで `npx skills add rileycx/better-microcopy` を実行してエージェントを選ぶ。導入後、READMEの例にならい、対象画面を指定してUI文言の確認を依頼する。例: `Use better-microcopy on the export dialog. Check what the export handler actually sends. Edit only the UI text and flag anything you can’t verify.`

## 変更履歴

- 2027-01-01: 初回登録
