---
name: "VibeOffice"
genre: "other"
url: "https://github.com/tcchen2026/VibeOffice"
flags: ["unverified"]
risk_notes: "Chrome・EdgeへのインストールはREADMEに記載されているが、完全なオフライン動作の条件は記載されていない。互換性と内容保持は作者の報告であり、個別ファイルでの再現性は未確認。"
repo: "tcchen2026/VibeOffice"
stars: 1537
forks: 224
open_issues: 24
size_kb: 11392
language: "JavaScript"
created: "2026-10-08"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 23
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123443682699599934"]
fetched_at: "2026-12-25T03:58:29.846317+00:00"
---

# VibeOffice

## 出来ること

- Quireで.docxなどの文書、Ledgerで.xlsxなどの表計算、Lecternで.pptxなどのスライドを開いて保存できる。作者によると、編集非対応のマクロや埋め込みオブジェクトなどは保存時に保持し、失われる可能性がある内容は互換性チェッカーで警告する。

## 目的・背景

- Office 2003風のメニューを備え、ブラウザー内で文書を編集する。READMEではファイルを端末内で処理し、アップロードやサインインを不要としている。作者は公開テスト資料の4,697ファイルを使った比較検証を報告している。

## 依存関係

- プレーンなHTMLとJavaScriptで構成され、ビルド工程は不要とされる。コードの一部には互換ライセンスの他プロジェクト由来のものがあり、作者は別途クレジットを掲載している。

## 実行条件

- ブラウザーで利用できる。READMEによるとChromeとEdgeではStart Centerからインストール可能。完全なオフライン動作条件は不明。重要なファイルは編集前にコピーを保存することを作者が推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- https://vibeoffice.work を開き、Start Centerでファイルを開くか、空白ページまたはテンプレートから新規作成する。編集後は対応形式で保存する。

## 変更履歴

- 2026-12-25: 初回登録
