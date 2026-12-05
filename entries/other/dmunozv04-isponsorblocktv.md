---
name: "iSponsorBlockTV"
genre: "other"
url: "https://github.com/dmunozv04/iSponsorBlockTV"
repo: "dmunozv04/iSponsorBlockTV"
license: "GPL-3.0"
stars: 7321
language: "Python"
created: "2022-01-15"
updated: "2026-11-19"
forks: 335
open_issues: 81
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 663
archived: false
flags: ["unverified"]
risk_notes: "READMEではShortsはYouTube側の制限により完全対応ではないと説明されている。Apple TVではAirPlayで別スピーカーへ音声を送る場合、広告ミュートは動作しない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119720398912631165"]
fetched_at: "2026-11-24T01:34:47.121807+00:00"
---

# iSponsorBlockTV

> 出典の確認日時: 2026-11-24 01:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- YouTube for TVアプリに接続し、SponsorBlock APIを使ってスポンサー区間やイントロなどの動画内セグメントを自動スキップする自己ホスト型アプリ。YouTube広告の自動ミュートと、「広告をスキップ」ボタンが利用可能になった時点での自動押下にも対応するとREADMEに記載されている。READMEの互換性表ではApple TV、Samsung TV (Tizen)、LG TV (WebOS)、Android TV、Chromecast、Google TV、Roku、Fire TV、CCwGTV、Nintendo Switch、Xbox One/Series、Playstation 4/5が動作確認済みとして挙げられている。

## 目的・背景

- YouTube for TVでSponsorBlockのセグメントスキップや広告操作を自動化するためのアプリ。

## 依存関係

- READMEが挙げるライブラリは、デバイスとの通信に使うpyytlounge、asyncio、aiohttp、async-cache、設定用グラフィカル画面に使うTextual、自動検出に使うssdp。

## 実行条件

- ネットワーク経由でyoutube.comへアクセスできるコンピューター上で実行する。実行コンピューターが対象デバイスと同じネットワークにある必要はないが、自動検出を使う場合はセットアップ中に同じネットワーク上にある必要がある。自動検出の代わりにYouTube TVアプリの設定画面にあるコードを使ってデバイスを手動追加できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationリンク先Wikiを参照してインストールする。セットアップ時に自動検出する場合は実行コンピューターとデバイスを同じネットワークに接続する。手動追加の場合はYouTube TVアプリの設定画面からコードを取得して登録する。

## 変更履歴

- 2026-12-05: 初回登録
