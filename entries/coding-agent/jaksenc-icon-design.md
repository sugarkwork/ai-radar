---
name: "Icon Design"
genre: "coding-agent"
url: "https://github.com/Jaksenc/icon-design"
repo: "Jaksenc/icon-design"
license: "MIT"
stars: 1100
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 59
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 288
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2133912414416437715"]
fetched_at: "2026-12-23T11:40:40.605094+00:00"
---

# Icon Design

## 出来ること

- 作者のREADMEによると、既存のアイコンに合わせたSVG作成、位置や線幅の調整、SVGフォルダーの監査、アイコンセットの新規作成に利用できる。明暗背景とテキスト横での比較も案内されている。実用性・再現性は未確認。

## 目的・背景

- Claude Code、Codex、Cursor向けのアイコン設計スキル。READMEでは既存のアイコンパッケージやラッパー、隣接SVGを調べ、線幅や視覚的な重みを合わせる手順を説明している。

## 依存関係

- READMEによると、同梱のローカルSVGチェッカーはPython 3.10以上で追加依存なし。クイックインストールにはnpxを使用する。

## 実行条件

- READMEにはClaude Code、Codex、Cursor向けの導入方法がある。Claude Codeのプラグイン導入例にはバージョン条件が記載されている。OSの対応範囲はREADMEでは明示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add Jaksenc/icon-design -g` で導入する。プロジェクト限定なら `-g` を外す。導入後に「Add a custom icon for shift handoff that matches our Lucide icons.」などと依頼する。ローカル監査は `python3 skills/icon-design/scripts/icon_tool.py audit skills/icon-design/examples/basic --use-size 16`。

## 変更履歴

- 2026-12-23: 初回登録
