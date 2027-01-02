---
name: "LocalDoc"
genre: "other"
url: "https://github.com/liuguowei4/LocalDoc"
repo: "liuguowei4/LocalDoc"
stars: 506
forks: 61
open_issues: 3
size_kb: 7582
language: "TypeScript"
created: "2026-12-12"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 54
commits_90d: 54
commit_cadence: "daily"
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2139069168532005203"]
fetched_at: "2027-01-02T01:24:12.312328+00:00"
---

# LocalDoc

## 出来ること

- READMEによると、PDFと画像の比較、PDFの結合・分割、画像とPDFの相互変換、画像・PDFの圧縮、OCR文字抽出、透かし追加、機密情報の検出とマスキングに対応します。作者はローカル・オフライン処理を掲げています。

## 目的・背景

- READMEでは、SmallpdfやAdobe Acrobatの代替となる、プライバシーを重視したローカル文書ツールキットとして説明されています。機能やプライバシーに関する説明はREADME記載の内容です。

## 依存関係

- ソースから開発する場合はNode.js 22.13以降とnpmが必要です。READMEによると、初回の依存関係取得には通常ネット接続が必要で、インストールスクリプトがOCRモデル、PDFフォント、WebAssemblyファイルをローカルに配置します。便携版はアプリ、フォント、PDFエンジン、中英OCRデータをHTMLファイルに含むと説明されています。

## 実行条件

- 便携版はZIPを展開してLocalDoc.htmlをデスクトップ版ChromeまたはEdgeで開く手順が記載されています。開発時はnpm ci後にnpm run dev、Dockerではイメージ構築後にコンテナを起動します。自ホスト向けWeb版にはNode.jsでの実行が必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: UIの対応言語として日本語は記載されていません。OCRは横書き日本語モデルを現在のファイルに読み込めるとの記載がありますが、日本語モデルの入手条件や対応範囲の詳細はこのREADME抜粋からは不明です。（出典: https://github.com/liuguowei4/LocalDoc）

## 最短手順

- 1. GitHub ReleasesからLocalDoc-Portable.zipを取得します。READMEはSource codeではなく同名の便携版添付を選ぶよう案内しています。
2. ZIPを展開し、LocalDoc.htmlをChromeまたはEdgeで開きます。
3. 画面でツールを選び、ファイルを追加して操作します。READMEには初回の試用例として「智能打码脱敏」の「批量示例」からファイルを確認・書き出す手順があります。

## 変更履歴

- 2027-01-02: 初回登録
