---
name: "html-anime"
genre: "video-gen"
url: "https://github.com/blixvip/html-anime"
repo: "blixvip/html-anime"
license: "MIT"
stars: 305
language: "JavaScript"
created: "2026-09-27"
updated: "2026-12-25"
forks: 87
open_issues: 12
commits_30d: 28
commit_cadence: "daily"
commits_90d: 82
size_kb: 37639
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137901069581660486"]
fetched_at: "2027-01-01T00:03:51.333975+00:00"
---

# html-anime

## 出来ること

- 文章からショットシートを作り、Claude、Codex、Cursor、Grokなどのコーディングエージェントに渡してHTMLのフレームを描かせるアニメ制作向けのリポジトリ。READMEでは、複数シーンのHTMLをレンダリングして無音のMP4に組み立てる手順も説明されています。動画モデルは呼び出さないと記載されています。

## 目的・背景

- シーンの文章をショットシートにまとめ、HTMLで描画したフレームをHyperFrames向けにタイミング設定する制作フローを提供します。

## 依存関係

- シート作成はブラウザー上のサイト、またはNode.js 20以上で利用できます。動画レンダリングにはnpm依存関係、FFmpeg、ffprobe、Chromiumが必要です。

## 実行条件

- リポジトリのフォルダーからサイトを配信して開きます。Node.jsでは`harness/compile.js`でシートを生成できます。動画は`npm install`後、Chromiumをインストールするか`CHROMIUM_PATH`を設定し、`npm run film:full`で生成します。出力は無音で、音声ミキシングは未実装です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/blixvip/html-anime.git`してリポジトリを取得します。2. フォルダーをコーディングエージェントで開き、README記載のショットシートを最初のメッセージとして渡します。サイトでシートを作る場合は、リポジトリのフォルダーを`python -m http.server`で配信してブラウザーで開きます。

## 変更履歴

- 2027-01-01: 初回登録
