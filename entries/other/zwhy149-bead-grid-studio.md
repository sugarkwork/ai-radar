---
name: "Bead Grid Studio"
genre: "other"
url: "https://github.com/zwhy149/bead-grid-studio"
repo: "zwhy149/bead-grid-studio"
license: "Apache-2.0"
stars: 219
language: "JavaScript"
created: "2026-08-15"
updated: "2026-11-30"
forks: 27
open_issues: 16
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 15
size_kb: 2917
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/dextune/status/2120494251624526196"]
fetched_at: "2026-12-02T23:19:36.088662+00:00"
---

# Bead Grid Studio

## 出来ること

- READMEによると、画像をフューズビーズ図案に変換し、色合わせ、セル単位の色コード、盤面ガイド、材料数の算出を行う。図案はブラシ・消しゴム・スポイト・反転・回転などで編集でき、PNGの組み立てシート、編集可能なJSONプロジェクト、CSV材料リストを出力できる。変換と編集はブラウザー内で行うと説明されている。

## 目的・背景

- 画像から編集可能で印刷可能なビーズ図案を作成し、配置や材料の準備、作業の再開を助けるツール。READMEでは、アカウント、画像アップロードAPI、解析SDK、クラウド変換サービスを使わないローカル優先設計と説明している。

## 依存関係

- 通常利用はブラウザーで動作し、インストール不要。CLI・自動化、コアパッケージの利用、開発にはNode.jsが必要とREADMEに記載されている。

## 実行条件

- ライブデモはブラウザーで利用できる。オフライン利用ではReleaseから単体HTMLを取得し、Chrome、Edge、Firefox、Safariで開く手順が示されている。ポータブルHTMLはCDN依存なしとREADMEに記載。スマートフォンではPWAをHTTPSから一度読み込む必要があり、オフライン利用時はキャッシュ済みページが対象。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタート: ライブデモを開き、「Try a Sample」でサンプル図案を表示する。セル数または物理ボードを選び、色やセルを調整する。「Start Making」で色ごとに作業するか、「Export Pattern」で色コード付きシートを出力する。必要に応じて材料CSVとJSONプロジェクトを保存する。自分の画像を使う場合は「Choose Image」からPNG、JPEG、WebP、GIFを選ぶ。

## 変更履歴

- 2026-12-04: 初回登録
