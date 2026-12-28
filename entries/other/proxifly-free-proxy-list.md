---
name: "Proxifly free proxy list"
genre: "other"
url: "https://github.com/proxifly/free-proxy-list"
repo: "proxifly/free-proxy-list"
license: "GPL-3.0"
stars: 7285
language: "unknown"
created: "2023-07-13"
updated: "2026-12-28"
forks: 818
open_issues: 3
commits_30d: 92
commit_cadence: "daily"
commits_90d: 100
size_kb: 5988171
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は60か国・806件と述べるが、README掲載の2026-12-28更新値は153か国・14,424件。投稿時点の値との関係は不明。 投稿記載の60か国・806件に対し、READMEは2026-12-28の更新で153か国・14,424件と記載しています。件数は変動するため、投稿時点の値かどうかは確認できません。README記載の稼働判定や更新を独立検証したものではありません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2130571147460927734"]
fetched_at: "2026-12-28T18:11:58.923301+00:00"
---

# Proxifly free proxy list

## 出来ること

- HTTP、HTTPS、SOCKS4、SOCKS5のプロキシ一覧を、プロトコル別・国別にJSON、TXT、CSV、YAML形式で取得できます。READMEは5分ごとの更新・検証、重複なしを説明しています。

## 目的・背景

- READMEによると、公開されているプロキシを定期的に収集し、プロトコルや国で整理して提供するプロジェクトです。README掲載の2026-12-28時点の更新情報は153か国・14,424件です。

## 依存関係

- 一覧ファイルの直接取得にはREADME掲載のURLを利用できます。公式NPMモジュールを使う手順も掲載されており、npm install proxiflyで導入します。

## 実行条件

- NPMモジュール利用にはnpm環境が必要です。READMEにNode.jsの対応バージョンは記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、全プロキシ一覧をcurl -sL https://cdn.jsdelivr.net/gh/proxifly/free-proxy-list@main/proxies/all/data.txt -o all.txt で取得できます。プロトコル別・国別のファイルはREADMEの一覧表から形式を選択します。

## 変更履歴

- 2026-12-28: 初回登録
