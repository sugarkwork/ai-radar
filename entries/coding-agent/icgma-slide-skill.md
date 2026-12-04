---
name: "Slide Skill"
genre: "coding-agent"
url: "https://github.com/icgma/slide-skill"
repo: "icgma/slide-skill"
license: "MIT"
stars: 18
language: "Python"
created: "2026-05-17"
updated: "2026-09-08"
forks: 4
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14586
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:47:19.248248+00:00"
---

# Slide Skill

## 出来ること

- PDF、Markdown、DOCX、URLなどの素材から、SVGを中間形式として編集可能なPowerPoint（PPTX）を生成するツールキットです。READMEは、32種類のテーマ、複数のスライドレイアウト、SVGの検査やPPTXの検証、テンプレートへの内容入力を機能として紹介しています。

## 目的・背景

- READMEでは、バイナリだけでは確認しにくいスライドや、画像化され編集できない出力の課題に対し、確認・差分比較できるSVGを経由してネイティブ編集可能なPPTXを作る目的を説明しています。

## 依存関係

- READMEのクイックスタートは `pip install -e .` を案内しています。依存パッケージの一覧は、提示されたREADME部分では確認できません。

## 実行条件

- READMEはPython 3.11以降を掲げています。`OPENAI_API_KEY` があればAI作成スライドを使い、キーがなければ決定的な `fast` レンダラーにフォールバックすると説明しています。READMEによれば `fast` はAPIキー不要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install -e .` の後、`slide-skill quickstart your-notes.md --theme dark-tech` を実行します。出力先はREADMEで `exports/*.pptx` と案内されています。

## 変更履歴

- 2026-12-04: 初回登録
