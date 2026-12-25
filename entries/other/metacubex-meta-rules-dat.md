---
name: "MetaCubeX/meta-rules-dat"
genre: "other"
url: "https://github.com/MetaCubeX/meta-rules-dat"
repo: "MetaCubeX/meta-rules-dat"
license: "GPL-3.0"
stars: 5965
language: "Go"
created: "2023-03-07"
updated: "2026-12-25"
forks: 834
open_issues: 105
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 113724
archived: false
flags: ["unverified"]
risk_notes: "READMEは毎日更新と説明していますが、提示された取得情報では直近30日・90日のコミットはいずれも6件です。更新頻度の説明と取得時点の実績は区別してください。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123663128520958126"]
fetched_at: "2026-12-25T16:39:58.877441+00:00"
---

# MetaCubeX/meta-rules-dat

## 出来ること

- mihomo と sing-box 向けの GeoIP、GeoSite、ASN データベースおよびルールセットを自動構築する。READMEには配布ファイルとsha256sum検証ファイル、mihomoのrule-provider・DNS・ルール設定例が掲載されている。

## 目的・背景

- ルールに使うドメイン・IP等の分類データを生成して配布する。GeoSiteの完全版・軽量版について、上流データやカテゴリの統合・追加・除外方法をREADMEで説明している。

## 依存関係

- READMEのローカル構築手順では、v2fly/domain-list-communityとcokebar/gfwlist2dnsmasqをローカルに取得する例が示されている。提示されたREADME抜粋の末尾が途中で切れているため、全依存関係は確認できない。

## 実行条件

- READMEはGo製の内蔵ビルダーで標準geosite.datとgeosite-lite.datを生成すると説明している。提示された抜粋では完全な実行条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のmihomo例を参照し、rule-providersで配布ブランチの.mrsを指定し、rulesでRULE-SETやGEOSITEを利用する。例ではproviderのintervalを86400秒に設定している。

## 変更履歴

- 2026-12-25: 初回登録
