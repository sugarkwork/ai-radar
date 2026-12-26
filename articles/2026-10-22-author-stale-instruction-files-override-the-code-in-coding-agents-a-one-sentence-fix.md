---
name: "Stale Instruction Files Override the Code in Coding Agents: A One-Sentence Fix"
genre: "article"
url: "https://arxiv.org/abs/2610.30571"
published: "2026-10-22"
flags: ["unverified"]
risk_notes: "結果は40個のPythonプロジェクトを用い、Claude CodeとCodex CLIで行った320回の実験に基づく。別のエージェント、プロジェクト、指示の状況でも同様の結果になるかは、この資料だけでは確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2135950342680428766"]
fetched_at: "2026-12-26T22:51:50.229355+00:00"
---

# Stale Instruction Files Override the Code in Coding Agents: A One-Sentence Fix

## テーマ

- プロジェクト内の指示ファイルが既存コードの慣習と食い違うとき、コーディングエージェントがどちらを優先するかを調べた研究。

## 著者の主張

- 論文の要旨によると、40個のPythonプロジェクトで指示ファイルとコードの慣習を意図的に食い違わせ、Claude CodeとCodex CLIで計320回の実行を比較。既存コードを優先するようユーザーレベルの指示に一文を加えると、コードに従った選択の割合が4.2%から91.4%に上がり、既存コードの書き換えが止まり、テスト合格率が89.4%から100%になったと著者らは報告している。

## 裏取り・注意点

- 上記の数値と原因説明は論文要旨に記載された著者らの実験結果・解釈であり、独立した再現実験として確認したものではない。実験対象は記載されたPythonプロジェクト、エージェント、条件に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。公開日、著者、実験方法および要旨の結果を確認。

## 変更履歴

- 2026-12-26: 初回登録
