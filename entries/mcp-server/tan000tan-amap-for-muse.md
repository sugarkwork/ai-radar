---
name: "amap-for-muse"
genre: "mcp-server"
url: "https://github.com/tan000tan/amap-for-muse"
repo: "tan000tan/amap-for-muse"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-21"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 24
archived: false
flags: ["unverified"]
risk_notes: "15ツールの接続や各機能の実測状況はREADMEにある作者の報告で、独立確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:38.742204+00:00"
---

# amap-for-muse

## 出来ること

- READMEによると、高徳地図の公式MCP Serverの15ツールをMuseに接続するカスタムコネクター。地点検索・詳細検索、徒歩／自転車／自動車／公共交通のルート計画、天気・地理座標変換・距離計算、専用地図・ナビ・タクシー呼び出しリンク生成を案内している。作者は地点検索、地理座標変換、周辺検索、天気、徒歩・自動車・公共交通の経路と徒歩ナビリンクを実測済みと記載。

## 目的・背景

- READMEは、Museに内蔵されていない高徳地図接続機能を、公式MCP Serverを使うカスタムコネクターとして提供するものと説明している。コミュニティ製で、高徳またはMuseの公式プロジェクトではない。

## 依存関係

- README記載の前提はMuseアカウント、高徳オープンプラットフォームのアカウントとWebサービス用Key。ナビリンクをアプリで開くにはスマートフォンに高徳地図アプリが必要。手動導入ではMuseの資格情報登録機能を使い、Python 3でクライアントを実行する手順が記載されている。

## 実行条件

- READMEの手動導入手順は、connector/をMuseの `~/workspace/custom-connectors/custom.amap/` に置き、資格情報providerを `amap`、query_paramを `key`、hostを `mcp.amap.com` として登録し、`python3 connector/bin/client.py list-tools` を実行してツール一覧を確認する。Keyは高徳側で「Web服务」を選ぶよう記載。利用には高徳アカウントのAPI枠を消費する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 高徳オープンプラットフォームでアプリを作成し、「Web服务」用Keyを用意する。2. READMEの案内文とリポジトリURLをMuseに渡して自動導入するか、connector/を所定のカスタムコネクター配置先に置き、資格情報を登録する。3. `python3 connector/bin/client.py list-tools` でツール一覧を確認する。徒歩ナビにはREADME記載の `amapuri://route/plan/` 形式と `t=2` を使う。

## 変更履歴

- 2026-12-28: 初回登録
