---
name: "img2table"
genre: "other"
url: "https://github.com/xavctn/img2table"
flags: ["unverified"]
risk_notes: "投稿の「誤りをチェック」はREADMEで機能として確認できず、抽出精度や実用性も独立検証されていません。"
repo: "xavctn/img2table"
stars: 909
forks: 121
open_issues: 84
size_kb: 10654
language: "Python"
created: "2022-03-21"
updated: "2026-11-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138938296042463584"]
fetched_at: "2027-01-01T21:27:34.032523+00:00"
---

# img2table

## 出来ること

- 公式READMEによると、ネイティブPDF・スキャンPDF・画像から表を抽出し、結合セルを含む表を扱えます。抽出結果はPandas DataFrame形式で取得でき、元の構造を保ったExcel出力に対応します。投稿にある読み取り結果の誤りチェックはREADMEで確認できません。

## 目的・背景

- READMEはOpenCVによる画像処理を使う表抽出ライブラリと説明しています。ニューラルネットワークを使う手法に対する、CPU利用向けの軽量な代替手段として紹介されています。これはREADMEの説明であり、独立した性能比較ではありません。

## 依存関係

- READMEではOpenCVベースと説明されています。OCRにはTesseract、PaddleOCR、EasyOCR、docTR、Surya、RapidOCR、Google Vision、AWS Textract、Azure Cognitive Servicesなどを選べます。利用するOCRによって追加パッケージや外部サービスが異なります。

## 実行条件

- Pythonライブラリで、READMEはpipによるインストールを案内しています。Tesseractを使う標準インストールのほか、OCRごとの追加オプションがあります。対応OSや必要なPythonの版は、添付READMEの範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、画像には`img2table.document.Image`、PDFには`img2table.document.PDF`を使って入力を作成します。必要ならOCRクラスを初期化し、抽出・Excel出力を行います。PDFではページ番号や傾き補正、ネイティブPDFのテキスト抽出を指定できます。

## 変更履歴

- 2027-01-01: 初回登録
