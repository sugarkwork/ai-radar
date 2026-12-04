---
name: "antialgorithm"
genre: "coding-agent"
url: "https://github.com/mankidev/antialgorithm"
flags: ["unverified"]
risk_notes: "機能の対応言語はREADMEに記載がありません。READMEの翻訳は機能の言語対応を示す根拠ではありません。"
repo: "mankidev/antialgorithm"
stars: 975
forks: 62
open_issues: 0
size_kb: 2355
language: "Python"
created: "2026-11-14"
updated: "2026-11-26"
archived: false
license: "MIT"
commits_30d: 84
commits_90d: 84
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/enhanced_jp/status/2125530160195850502"]
fetched_at: "2026-11-29T05:30:45.636348+00:00"
---

# antialgorithm

## 出来ること

- 創作作業向けのagent skillです。モデルに最初の平均的な案を言語化させ、プロジェクトに基づく理由をつけてそこから離れるよう促します。`seed.py`は視覚・文章・アイデアの出発点を生成し、`moves.py`は過去に使った主要な発想を記録します。`rough.py`はSVGに手描き風の揺らぎを加え、`check.py`はSVGを描画して、はみ出し・重なり・コントラスト・文字サイズを確認します。

## 目的・背景

- 名前、物語、ゲームのアイデア、ポスター、UIなどの創作で、無難な最初の案からプロジェクト固有の根拠をもって離れることを狙ったskillです。READMEの作例では、同じポスター依頼による、skillなしの6回分と、作成中に行った約12回分から選んだ作例を比較しています。これは作者が示した作例であり、独立した効果検証ではありません。

## 依存関係

- スクリプトにはPython 3が必要です。READMEによると、`check.py`にはnumpy、Pillow、および`rsvg-convert`かcairosvgが必要です。

## 実行条件

- Codex、Cursor、OpenCode、Claude Codeなど、skillを読み込むagent向けです。`check.py`はSVGを描画して検査します。手描き風の加工を行う`rough.py`は、印刷・絵具・スタンプ・インクのような手法向けと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- skills CLIを使う場合は、`npx skills add mankidev/antialgorithm`を実行します。READMEには、agentのskillsフォルダへcloneする方法と、Claude Codeでのpluginインストール方法も記載されています。

## 変更履歴

- 2026-12-04: 初回登録
