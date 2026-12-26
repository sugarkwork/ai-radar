---
name: "RapidDoc"
genre: "rag"
url: "https://github.com/RapidAI/RapidDoc"
repo: "RapidAI/RapidDoc"
license: "Apache-2.0"
stars: 311
language: "Python"
created: "2025-08-23"
updated: "2026-12-25"
forks: 50
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 241117
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132822303860035897"]
fetched_at: "2026-12-26T09:58:44.114693+00:00"
---

# RapidDoc

## 出来ること

- 公式READMEによると、PDFやOffice文書をMarkdownとJSONへ変換する。PDF解析では版面分析、文字認識、数式認識、表構造の復元、読み順の再構成を行う。DOC/DOCX、XLS/XLSX、PPT/PPTXはOfficeネイティブ解析に対応すると記載されている。

## 目的・背景

- 電子版・スキャン版PDFやOffice文書を解析し、論文、電子書籍、AI知識ベース作成などに利用する用途が投稿で紹介されている。投稿の「CPUで実行可能」という主張は、READMEにもCPU向けインストール手順とCPU対応の記載がある。

## 依存関係

- Python原生パッケージではPython 3.10–3.14の独立環境を案内。CPU利用は `pip install "rapid-doc[cpu]"`。READMEでは初回実行時に必要なモデルを自動ダウンロードすると説明している。

## 実行条件

- READMEに記載されたPython原生パッケージの環境はPython 3.10–3.14。CPU、CUDA、DirectML、WebGPUなどの実行先が記載されている。GPUを使用する場合はCUDA/cuDNN要件の確認が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
pip install "rapid-doc[cpu]"
```

```python
from rapid_doc import RapidDoc

engine = RapidDoc()
result = engine("document.pdf", output_dir="output")
print(result.markdown)
```
初回実行時に必要なモデルが自動ダウンロードされ、解析結果は `output` に保存されるとREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録
