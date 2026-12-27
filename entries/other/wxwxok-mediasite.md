---
name: "mediasite"
genre: "other"
url: "https://github.com/wxwxOk/mediasite"
flags: ["unverified"]
risk_notes: "READMEの機能・再生・構成に関する説明は作者による記載で、独立した動作検証はしていない。磁力リンクやDHTの利用に関する法的条件は地域によって異なるとREADMEに記載されている。"
repo: "wxwxOk/mediasite"
stars: 49
forks: 9
open_issues: 0
size_kb: 823
language: "JavaScript"
created: "2026-09-24"
updated: "2026-10-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2125092547567521927"]
fetched_at: "2026-12-27T21:29:20.467008+00:00"
---

# mediasite

## 出来ること

- TMDBの映画・ドラマのランキングを種類・年・ジャンルなどで絞り込み、TMDB・豆瓣・Rotten Tomatoesの評価を参照できる。作品ごとにDHT索引を検索し、シード数・解像度・字幕・シーズンや話数で整理する。READMEは磁力リンクからBTストリーミング再生し、対応形式は直接再生、HEVC・10bit・AC3/DTSなどはHLS変換すると説明している。

## 目的・背景

- 映画・ドラマの発見、評価確認、磁力リンク検索、クローラー制御をまとめたセルフホスト型サイト。DHTの取得・分類にはbitmagnetを使い、このリポジトリはサイト、クローラー制御、デプロイ構成を提供するとREADMEに記載されている。

## 依存関係

- DockerとDocker Compose、Node.js 20以上（クローラー制御agent用）、TMDBの認証情報が前提。bitmagnetとPostgreSQLを含むクローラースタックを使用し、サイト構築時はnpm registryへのアクセスが必要。再生sidecarの初回イメージ取得は約4.6GBとREADMEに記載されている。

## 実行条件

- READMEの手順は、クローラースタック、サイト、ホスト上の制御agentを別々に構成する。サイトはDocker Composeで起動し、agentはユーザーsystemdサービスとして設定する。TMDB_TOKENまたはTMDB_KEY、クローラー用TMDB_API_KEYを設定する。外部公開時はSITE_PASSWORDを設定するようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「快速开始」に従い、リポジトリを取得してcrawler配下で.envを設定し、bitmagnetとPostgreSQLを起動してcrawlerコンテナを作成する。次にweb配下で共有dataディレクトリを作成し.envを設定してdocker compose up -d --buildを実行する。最後にcrawler-agentのsystemdユーザーサービスを配置・有効化する。配置先が/opt/mediasite以外ならサービス設定内のパスも変更する。

## 変更履歴

- 2026-12-27: 初回登録
