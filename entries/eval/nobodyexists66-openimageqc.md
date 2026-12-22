---
name: "OpenImageQC"
genre: "eval"
url: "https://github.com/nobodyexists66/OpenImageQC"
flags: ["unverified"]
risk_notes: "READMEのHTMLダウンロード先は matekate1995/OpenImageQC で、対象リポジトリの所有者と異なる。配布物と対象リポジトリの同一性は不明。画像比較の推薦は参考値であり、精細度・人体構造・権利・販売先の審査通過は保証されない。"
repo: "nobodyexists66/OpenImageQC"
stars: 2
forks: 0
open_issues: 0
size_kb: 20465
language: "HTML"
created: "2026-12-14"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2134116005362479388"]
fetched_at: "2026-12-22T14:40:49.569914+00:00"
---

# OpenImageQC

## 出来ること

- 画像の解像度、完全重複、類似画像、明暗の偏りをチェックし、目視確認と採否の記録ができる。2～4枚の比較候補を推薦し、選択した原本をZIPで保存できる。CSV・JSONには自動判定と手動判断を含められる。

## 目的・背景

- 納品前の画像バッチ確認を支援する。READMEによると類似判定は差分ハッシュを使用し、切り抜きを見逃したり異なる構図を警告したりする場合がある。推薦結果も手動確認が必要。

## 依存関係

- ブラウザー版は現行のデスクトップブラウザーを使用する。フォルダー選択や画像形式の読み込みはブラウザーの対応状況に依存する。任意のPython版はPython 3.12とTkinterを使用し、MediaPipe補助機能には追加依存関係が必要。

## 実行条件

- ブラウザー版はサーバー、APIキー、インストール、インターネット接続が不要とREADMEに記載されている。ZIP出力は2 GB未満が推奨される。別のPython版はOpenAI APIに画像を送信でき、料金が発生する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLファイルをブラウザーで開く。Add imagesで画像を追加し、矢印キーで移動、1・2・3で採用・要確認・却下を記録する。終了前にCSVまたはJSONを保存する。比較する場合は2～4枚を追加してPick a pairを選び、必要に応じて手動修正後にDownload ZIPを使う。

## 変更履歴

- 2026-12-22: 初回登録
