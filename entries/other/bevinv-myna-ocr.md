---
name: "Myna OCR"
genre: "other"
url: "https://github.com/BevinV/myna-ocr"
flags: ["unverified"]
risk_notes: "性能値は開発者による測定。旧式スキャンの精度はREADMEのolmOCR-Bench旧式スキャン項目で29.7。独立した性能評価は確認していない。"
repo: "BevinV/myna-ocr"
stars: 61
forks: 5
open_issues: 1
size_kb: 15101
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2133901844892262412"]
fetched_at: "2026-12-23T12:13:03.426623+00:00"
---

# Myna OCR

## 出来ること

- PDFの既存テキスト層を利用し、スキャン画像や画像領域には文字検出・認識を適用する。レイアウトの読み順整理、表のHTML化、数式のLaTeX化に対応するとREADMEは説明している。HTML、座標付きJSON、重ね合わせ画像、検索可能なPDFを出力できる。

## 目的・背景

- 小型ONNXモデルを組み合わせ、GPUなしで文書を構造化する設計。開発者測定ではMyna 1.0.0のOmniParseBench総合値は83.0。全2,937ページ、16,288テストを対象とし、比較対象の保存済み予測を同じ採点器で評価したと説明している。

## 依存関係

- Python 3.10以上。モデル重みは別途Hugging Faceから取得する。READMEではOpenCVとpypdfium2をバージョン5未満に制限している。任意の高速化用Cライブラリのビルドにはgccが必要。

## 実行条件

- CPU実行を想定。モデルフォルダーを指定する。READMEはConverterをプロセスごとに1つ使用し、並列処理にはプロセスを使うよう指定している。convert()をまたいで他のpypdfium2文書を開いたままにしない。

対応言語: READMEはOCR対象として26の文字体系を挙げ、Latin、Cyrillic、Greek、CJK、Hangul、Arabic、Hebrew、Brahmic、Thai、Lao、Khmer、Myanmar、Ethiopic、Armenian、Georgian、Sinhalaを列挙している。個別の自然言語一覧は不明。（出典: https://github.com/BevinV/myna-ocr）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。
```bash
pip install myna-ocr
pip install huggingface_hub
hf download greasebird/myna-ocr --local-dir models/
myna-ocr paper.pdf scan.png --models models/ --out out/
```


## 変更履歴

- 2026-12-23: 初回登録
