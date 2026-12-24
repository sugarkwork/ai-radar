---
name: "NX2Apple"
genre: "other"
url: "https://github.com/LNPANDY/NX2Apple"
repo: "LNPANDY/NX2Apple"
license: "MIT"
stars: 10862
language: "Swift"
created: "2026-10-20"
updated: "2026-12-22"
forks: 1271
open_issues: 108
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 381794
archived: false
flags: ["unverified"]
risk_notes: "unverified。READMEはゲームごとに互換性や実行結果が異なるとしているため、個別タイトル・端末での実用性と再現性は未確認。投稿の「約70タイトル」とREADMEの「645 game profiles」は記載単位が異なり、同じ対象の件数として照合できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Manorgw/status/2135834830940049512"]
fetched_at: "2026-12-24T02:05:10.833416+00:00"
---

# NX2Apple

## 出来ること

- 公式READMEでは、ユーザー自身のSwitchゲームダンプをビルドし、Apple silicon MacまたはiPhone/iPadで実行するランチャーとして説明されている。Macではゲームライブラリから起動でき、iPhone/iPad向けには複数ゲームを収めるシェルアプリをビルドする。これらはREADMEの説明であり、個別タイトルの動作は未検証。

## 目的・背景

- READMEによると、NX2Appleはnxnativeのコミュニティフォークで、実際のコード変換・Horizonホスト・NVNからMetalへの処理・ゲームプロファイルはnxnative側が担い、NX2Appleはランチャーと一部パッチを追加している。

## 依存関係

- READMEでは、アプリにビルドツールとPythonが同梱されるためHomebrewや別途のPython導入は不要としている。ビルドにはXcodeとiOS SDKが必要。NVNゲームでは指定されたXcode 27.2が必要とされ、`--allow-other-metal`を使う場合は例外と記載。

## 実行条件

- README記載の要件は、Apple silicon Mac、macOS 13以降、本人所有のNSP/XCIゲームダンプと本人の本体から取得した`prod.keys`。iPhone/iPad向けはiOS/iPadOS 26以降と最近の端末が必要で、旧端末は未テスト。MacなしでiOS IPAやframeworkをビルドする場合はWindows 10/11 x64を利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) GitHubのlatest releaseから`NX2Apple-macOS-arm64.zip`を取得して展開。2) 初回はアプリを右クリックして「Open」で起動。3) セットアップに従い、ビルド対象リポジトリを取得して必要ツールを確認。4) ゲームフォルダ、またはベースゲーム・更新データ・DLC・`prod.keys`を選び、「This Mac」か「iPhone / iPad」を指定してBuildを実行する。iPhone/iPad向けインストールはMacとのペアリングが必要とREADMEに記載されている。

## 変更履歴

- 2026-12-24: 初回登録
