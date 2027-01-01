---
name: "jev-skip"
genre: "other"
url: "https://github.com/valentynkit/jev-skip"
repo: "valentynkit/jev-skip"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-09-18"
updated: "2026-10-09"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7211
archived: false
flags: ["unverified"]
risk_notes: "READMEの精度・費用などの数値は、23本の動画に対するfixturesをVercel AI Gateway shim経由で測定した作者報告で、直接APIでの再測定は未実施。Chrome実行も作者の単一環境での測定であり、Firefoxは未検証。YouTubeの字幕取得方式は変更で動作しなくなる可能性がある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137904187614646449"]
fetched_at: "2027-01-01T00:01:59.708736+00:00"
---

# jev-skip

## 出来ること

- YouTube動画の字幕テキストを30秒単位の区間に分け、Jevに各区間の分類を問い合わせる。回答をカテゴリ別・確率別にシークバーへ表示し、設定したしきい値を超えた区間を自動スキップする。字幕がない場合は判定しない。

## 目的・背景

- READMEによると、SponsorBlockのような視聴者投稿のタイムスタンプがまだない動画でも、字幕テキストからスポンサー区間を推定する目的。README掲載の「スポンサー秒の77%を検出」「1動画$0.0008」等は、23動画のfixturesをVercel AI Gateway shim経由で測定した作者報告であり、直接APIで再測定するよう記載されている。

## 依存関係

- TypeSafe Jev APIとAPIキーが必要。デフォルトの接続先は https://api.typesafe.ai。ビルドにはnpmを使う。

## 実行条件

- README記載のビルド手順は `npm install && npm run build`。Chromeでは `dist/chrome-mv3` をunpacked extensionとして読み込む。Firefox向けには `npm run build:firefox` と `dist/firefox-mv2/manifest.json` の読み込み手順があるが、Firefoxでの実行は未検証。Chrome 153での字幕取得測定は作者の1環境で行われた。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをcloneし、`npm install && npm run build` を実行する。Chromeの `chrome://extensions` でDeveloper modeを有効にして `dist/chrome-mv3` をLoad unpackedする。拡張のpopupにTypeSafe APIキーを入力する。

## 変更履歴

- 2027-01-01: 初回登録
