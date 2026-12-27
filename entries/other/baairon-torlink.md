---
name: "torlink"
genre: "other"
url: "https://github.com/baairon/torlink"
repo: "baairon/torlink"
license: "MIT"
stars: 6817
language: "TypeScript"
created: "2026-06-25"
updated: "2026-12-23"
forks: 451
open_issues: 7
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 33
size_kb: 714
archived: false
flags: ["unverified"]
risk_notes: "Torrent検索・配布を扱うツール。検索元の稼働状況や取得物の内容・権利関係はREADMEだけでは確認できない。README記載の機能や安全性の説明は作者によるもので、独立検証ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Manorgw/status/2137014101679243518"]
fetched_at: "2026-12-27T20:55:24.853521+00:00"
---

# torlink

## 出来ること

- ターミナル上で複数のTorrent検索元を横断検索し、結果のサイズや共有者数を表示してダウンロードできる。検索カテゴリはゲーム、映画、テレビ、アニメ。TUIのほか、検索結果をJSONで返すheadlessモード、seed・watch・HTTP serve・files配信などのCLI機能もREADMEに記載されている。検索元や機能の説明は作者のREADMEによる。

## 目的・背景

- 作者は、検索サイトの偽ダウンロードボタンやポップアップ、利用できない結果を避けるため、選定した検索元を一括検索できるターミナルツールとして説明している。

## 依存関係

- READMEではNode.jsが必要とされている。開発時の依存関係インストールにはnpm installを案内。

## 実行条件

- README記載の起動方法は npx torlnk。対応OSや必要なNode.jsのバージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsをインストールし、ターミナルで npx torlnk を実行。検索語を入力して検索し、結果を選んで d キーで保存する。READMEによると、magnet link、infohash、.torrentファイルを入力・ドロップして扱う方法もある。

## 変更履歴

- 2026-12-27: 初回登録
