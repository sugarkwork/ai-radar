---
name: "Meta Muse API examples"
genre: "video-gen"
url: "https://github.com/useapi/muse-api"
repo: "useapi/muse-api"
license: "MIT"
stars: 42
language: "Python"
created: "2026-10-12"
updated: "2026-11-23"
forks: 10
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 48
size_kb: 4983
archived: false
flags: ["unverified"]
risk_notes: "Museの利用にはuseapi.netのAPIトークンとMuseアカウントが必要とREADMEに記載。料金はREADMEが2026年10月時点として示す情報で、現在の料金は未確認。機能別の対応自然言語、とくに画像・動画生成や音声出力の日本語対応はREADMEでは確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/HeLi8866/status/2124472939877961921"]
fetched_at: "2026-11-23T17:22:12.930397+00:00"
---

# Meta Muse API examples

> 出典の確認日時: 2026-11-23 17:21 UTC ～ 2026-11-23 17:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Muse APIを通じた画像生成、10秒の音声付き動画生成、複数写真の合成、古い写真の修復・カラー化、写真の人物を動画内の人物と入れ替える例を含む。話題から台本を作り、複数の縦型動画を生成してffmpegで結合するナレーション付きShorts例、Museエージェントと会話するHTMLチャットアプリ、Muse用エージェントスキル、n8nテンプレートも掲載。ホスト型MCPサーバーは画像・動画・チャット・ファイル・権限関連の37ツールを提供するとREADMEに記載されている。

## 目的・背景

- useapi.net提供のMuse APIを使う実行例集。READMEによると、生成物はasset IDとして次のジョブへ渡し、ダウンロードや再アップロードをせずに編集をつなげられる。

## 依存関係

- README記載のクイックスタートでは、Node.js v21以降またはPython 3.x（追加依存関係のインストール不要）、useapi.net APIトークン、Museアカウントが必要。ナレーション付きShortsのクリップ結合にはffmpegを使う。個別例の追加条件は各例のREADMEを参照。

## 実行条件

- APIを利用する例の実行にはuseapi.net APIトークンとMuseアカウントが必要。READMEはMuseサブスクリプションとしてFree、Power（月額20ドル）、Maximum（月額100ドル）を2026年10月時点の情報として記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `git clone https://github.com/useapi/muse-api.git` の後、`cd muse-api/images-videos`。Node.jsでは `node ./images-videos.mjs <API_TOKEN> <EMAIL>`、Pythonでは `python3 ./images-videos.py <API_TOKEN> <EMAIL>` を実行する。写真の修復と動画化に絞る場合はNode.jsコマンドに `--steps portrait-video` を指定する。

## 変更履歴

- 2026-12-05: 初回登録
