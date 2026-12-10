---
name: "Marker"
genre: "other"
url: "https://github.com/datalab-to/marker"
repo: "datalab-to/marker"
license: "Apache-2.0"
stars: 41230
language: "Python"
created: "2023-10-30"
updated: "2026-12-08"
forks: 2996
open_issues: 103
commits_30d: 47
commit_cadence: "daily"
commits_90d: 60
size_kb: 24130
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたベンチマーク値・比較結果は独立に検証していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/naka_1717/status/2121175122924986374"]
fetched_at: "2026-12-10T15:23:06.285721+00:00"
---

# Marker

## 出来ること

- 公式READMEによると、PDF、画像、PPTX、DOCX、XLSX、HTML、EPUBをMarkdown、JSON、chunks、HTMLに変換する。表、フォーム、数式、リンク、参照、コードブロックを整形し、画像の抽出・保存やヘッダー／フッターなどの除去にも対応すると説明されている。GPU、CPU、MPSで動作し、LLMによる精度向上は任意。

## 目的・背景

- READMEはMarkerを文書変換ツールとして紹介し、テキストや読み順、表構造、レイアウトを含む文書解析を用途として挙げている。ベンチマークの性能・比較値はREADME著者側の主張であり、独立測定結果ではない。

## 依存関係

- README抜粋には、ローカル実行に必要な依存パッケージやバージョンの記載がない。

## 実行条件

- READMEによるとGPU、CPU、MPSで動作する。モード別のハードウェア条件として、balancedはGPU＋CPU、vllmはGPU、fastはCPU／MPS、no_ocrはCPUと記載されている。

対応言語: READMEは対応言語を「all languages」と記載。（出典: https://github.com/datalab-to/marker）
日本語対応: READMEは全言語の文書変換に対応すると記載しており、日本語もその範囲に含むという説明。ただし日本語固有の品質・条件は抜粋で確認できない。（出典: https://github.com/datalab-to/marker）

## 最短手順

- 添付されたREADME抜粋には、インストールや変換を実行する具体的なコマンド手順が含まれていない。

## 変更履歴

- 2026-12-10: 初回登録
