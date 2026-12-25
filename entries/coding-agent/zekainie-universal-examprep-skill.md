---
name: "Exam Cram Coach"
genre: "coding-agent"
url: "https://github.com/ZeKaiNie/universal-examprep-skill"
repo: "ZeKaiNie/universal-examprep-skill"
license: "MIT"
stars: 721
language: "Python"
created: "2026-06-24"
updated: "2026-12-04"
forks: 53
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 19
size_kb: 9807
archived: false
flags: ["unverified"]
risk_notes: "READMEの学習効果やモデルテストの記述は作者による説明で、独立した実測ではない。対応モデルや実行環境による差があり得る。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133185045397709264"]
fetched_at: "2026-12-25T21:17:43.195036+00:00"
---

# Exam Cram Coach

## 出来ること

- READMEでは、講義資料・宿題・解答・過去問・公式集を使い、問題を一問ずつ解説する学習スキルと説明されている。各解答を資料中の公式または定義から始め、資料のファイル名とページを添える。条件を一つ変えた練習問題、短答の採点、記述解答の行ごとの採点、進捗や誤答の記録にも対応すると作者は説明している。

## 目的・背景

- 講義内容の要約や暗記カードではなく、授業で使う問題を通して試験の解法を練習することを目的とする。READMEは、条件変更問題で一般式から解かず既知の公式に数値を代入したために失点した学生の経験を、設計の背景として挙げている。

## 依存関係

- READMEの導入手順ではNode.js 18以上と、PDF利用時のpypdfium2が案内されている。READMEはオフラインでPython標準ライブラリを使う構成も説明している。

## 実行条件

- READMEはClaude Code、Codex、Cursor、Windsurf、Antigravity、Gemini CLI向けと記載。導入例は npx skills add ZeKaiNie/universal-examprep-skill。PDFを扱う場合は pypdfium2 のインストールも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以上の環境で `npx skills add ZeKaiNie/universal-examprep-skill` を実行し、PDFを使う場合は `pip install pypdfium2` を行う。講義資料、宿題、解答、過去問、公式集を一つのフォルダに置き、利用するエージェントにスキルの使用と資料フォルダ、学習開始箇所を伝える。

## 変更履歴

- 2026-12-25: 初回登録
