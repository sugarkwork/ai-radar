---
name: "deepdoctection"
genre: "other"
url: "https://github.com/deepdoctection/deepdoctection"
repo: "deepdoctection/deepdoctection"
license: "Apache-2.0"
stars: 3296
language: "Python"
created: "2021-12-09"
updated: "2026-12-19"
forks: 215
open_issues: 18
commits_30d: 39
commit_cadence: "daily"
commits_90d: 43
size_kb: 34956
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2136040688022114751"]
fetched_at: "2026-12-24T14:43:04.416396+00:00"
---

# deepdoctection

## 出来ること

- PDFやスキャン文書のレイアウト解析、OCR、文書・トークン分類を組み合わせた抽出パイプラインを構築できる。READMEはTesseract、docTR、AWS TextractによるOCR、表認識、ネイティブPDFのテキスト抽出などを挙げている。内蔵Analyzerの例ではPDFを解析し、ページの表をHTMLとして表示し、本文テキストを取得する。

## 目的・背景

- 文書から構造化データを抽出するワークフローの構築・実行、事前学習済みモデルの微調整と推論を行うPythonライブラリ。

## 依存関係

- 簡易導入例ではtimm、transformers、python-doctr、deepdoctectionをインストールする。完全導入ではDetectron2を別途導入し、PyTorchを別途インストールしてからdeepdoctection[full]を導入する。

## 実行条件

- Python 3.11以上、PyTorch 2.6以上。モデルの微調整にはGPUを推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境で `uv pip install timm transformers python-doctr deepdoctection` を実行する。README記載の例では `import deepdoctection as dd`、`analyzer = dd.get_dd_analyzer()`、`df = analyzer.analyze(path="/path/to/your/doc.pdf")` として解析し、`df.reset_state()` の後にページを取得する。`page.tables[0].html` で表のHTMLを参照し、`page.text` で本文を取得する。

## 変更履歴

- 2026-12-24: 初回登録
