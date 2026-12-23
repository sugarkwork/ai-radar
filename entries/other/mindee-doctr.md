---
name: "docTR"
genre: "other"
url: "https://github.com/mindee/doctr"
flags: ["unverified"]
risk_notes: "対応する自然言語とOSの条件は添付READMEの取得範囲では不明。"
repo: "mindee/doctr"
stars: 6476
forks: 712
open_issues: 16
size_kb: 876788
language: "Python"
created: "2021-01-08"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 52
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134006534317162981"]
fetched_at: "2026-12-23T12:33:14.032696+00:00"
---

# docTR

## 出来ること

- PDF・画像の文字検出と認識を行い、結果を辞書やMarkdownに出力できる。レイアウト、表、数式の検出もオプションで指定できる。

## 目的・背景

- 文書内の単語の位置と文字列を取得し、既存システムにOCRを組み込むためのライブラリ。検出と認識の二段階で処理する。

## 依存関係

- PyTorchを使用する。Webページ入力にはweasyprint、対話的な表示にはmatplotlibとmplcursorsが必要。

## 実行条件

- READMEではPython 3.11以上とpipを要求している。可視化・HTML・contrib用の追加依存関係はextrasで導入できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install python-doctr` で導入し、以下を実行する。
```python
from doctr.io import DocumentFile
from doctr.models import ocr_predictor

model = ocr_predictor(pretrained=True)
doc = DocumentFile.from_pdf("path/to/your/doc.pdf")
result = model(doc)
print(result.export())
```

## 変更履歴

- 2026-12-23: 初回登録
