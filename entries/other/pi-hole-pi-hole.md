---
name: "Pi-hole"
genre: "other"
url: "https://github.com/pi-hole/pi-hole"
repo: "pi-hole/pi-hole"
license: "unknown"
stars: 63241
language: "Shell"
created: "2014-06-08"
updated: "2027-01-02"
forks: 3452
open_issues: 35
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 9920
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIの取得値がunknownで、添付READMEからも特定できません。ライセンス条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Chenfacai0/status/2129980757376413821"]
fetched_at: "2027-01-02T11:39:00.110695+00:00"
---

# Pi-hole

## 出来ること

- READMEでは、Pi-holeをLinuxハードウェア上で動作するDNSシンクホールと説明しています。クライアント端末にソフトを入れずに不要コンテンツをブロックし、DNSクエリをキャッシュします。任意でDHCPサーバーとして使うこともできます。CLIで管理でき、Webダッシュボードは任意です。

## 目的・背景

- READMEは、利用者自身が管理するネットワークでプライバシーを保ちながら不要コンテンツを制御するオープンソースソフトウェアとして紹介しています。

## 依存関係

- 添付READMEには「minimal hardware and software requirements」とありますが、具体的な要件は記載されていません。

## 実行条件

- READMEはLinuxハードウェアでの利用を案内しています。最低限のハードウェア・ソフトウェア要件、対応OSやバージョンは添付本文では特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の自動インストール手順は `curl -sSL https://install.pi-hole.net | bash` です。READMEは、実行前にコードを確認できる代替方法として、公式リポジトリをcloneして `automated install/basic-install.sh` を `sudo bash` で実行する方法と、インストーラーをダウンロードして実行する方法も案内しています。インストール後は、ルーターのDHCPクライアントにPi-holeをDNSサーバーとして使わせる設定が必要です。

## 変更履歴

- 2027-01-02: 初回登録
