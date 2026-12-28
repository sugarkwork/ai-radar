---
name: "magnet-finder"
genre: "other"
url: "https://github.com/blueslmj/magnet-finder"
repo: "blueslmj/magnet-finder"
license: "unknown"
stars: 110
language: "JavaScript"
created: "2026-09-10"
updated: "2026-09-11"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 102
archived: false
flags: ["unverified"]
risk_notes: "検索元やseeders数は各サイトの公開情報に依存し、READMEも数値が古い・不完全な場合があると説明。READMEの実測値・テスト結果は作者の報告で、独立検証ではない。LANモードは同一ネットワーク上の機器から検索・タスク追加に利用できるため、READMEは信頼できるネットワークでのみ使うよう注意している。ライセンスはREADMEにMITとあるが、添付README以外のLICENSE本文は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2125364590192337333"]
fetched_at: "2026-12-28T07:53:52.174951+00:00"
---

# magnet-finder

## 出来ること

- TPB、therarbg、knaben、EZTVなどの検索結果をまとめ、infohashで重複排除してseeders数順に表示するWeb UIとCLI。データソースの選択、検索語の照合モード、最低seeders数の絞り込み、CSV・TXT・JSON・磁力リンクの出力を備える。qBittorrentへの送信にも対応するとREADMEに記載。

## 目的・背景

- READMEでは、複数の検索元で結果を個別に探す手間と、検索結果にseeders数が少ない項目が混在する課題に対し、結果を統合してseeders数を見やすくする目的を説明している。各サイトのseeders数はtracker統計に基づくスナップショットで、古い・不完全なことがあり、DHTやPEX上のpeerは含まれない場合がある。

## 依存関係

- README記載では外部依存パッケージなし。実行にはNode.js 18以降が必要。

## 実行条件

- Node.js 18以降。READMEにはWeb UIをlocalhostで起動する方法とCLIの例がある。Web UIは既定で127.0.0.1をlistenし、LAN公開には明示的に--lanまたは--hostを指定する。qBittorrent連携を使う場合はqBittorrent Web UIの設定と接続情報が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/blueslmj/magnet-finder.git`、`cd magnet-finder`、`npm start`でWeb UIを起動。CLIは`npm run search -- "検索語"`。npm installは不要と記載。

## 変更履歴

- 2026-12-28: 初回登録
