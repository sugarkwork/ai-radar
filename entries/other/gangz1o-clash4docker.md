---
name: "glash"
genre: "other"
url: "https://github.com/gangz1o/clash4docker"
repo: "gangz1o/clash4docker"
license: "unknown"
stars: 577
language: "TypeScript"
created: "2026-01-21"
updated: "2026-12-27"
forks: 59
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 15
size_kb: 4415
archived: false
flags: ["unverified"]
risk_notes: "「AIアカウントの風控対策」やIP純净度を使った選路の効果はREADMEにある作者側の説明で、独立した効果検証は確認していない。ライセンスはREADME内で確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2137548875929936334"]
fetched_at: "2026-12-28T18:08:21.083669+00:00"
---

# glash

## 出来ること

- READMEによると、DockerまたはLinux上でMihomoを管理するWebコントロールセンター。複数のサブスクリプションや共有リンクの取り込み、設定の統合、ノード選択、TUNを使った旁路由設定、LAN内機器ごとの振り分け、稼働監視や通知などを案内している。遅延とIPリスク評価を使った選路機能も作者が説明しているが、効果は独立検証されていない。

## 目的・背景

- READMEは、NASやLinuxサーバーでMihomoを使う際の設定変更、複数サブスクリプションの統合、障害時の復旧、旁路由としての利用を一つの管理画面で扱う目的を掲げている。これらはREADMEに記された作者側の説明。

## 依存関係

- README記載のDocker Compose手順ではDocker ComposeとMihomo内核を使う。ネイティブLinux手順ではインストールスクリプトを使い、READMEはglashdを静的な単一バイナリと説明している。旁路由用Compose例はhostネットワーク、NET_ADMIN、NET_RAW、/dev/net/tunを指定する。

## 実行条件

- READMEはDockerとネイティブLinuxの2方式を案内し、Linux側の対象例としてDebian、Ubuntu、Alpineを挙げている。Dockerイメージはlinux/amd64、arm64、armv7対応と記載。Docker Composeの例では9090番ポートのWeb画面へアクセスする。TUN旁路由の例ではホストのIP forwardingを有効にし、hostネットワークと必要な権限・デバイスを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker Compose例を用意して `docker compose up -d` を実行し、ブラウザーで `http://<宿主機またはNASのIP>:9090` を開いてウィザードからサブスクリプションまたは共有リンクを設定する。TUN旁路由構成ではREADME記載の `docker-compose.gateway.yml` を使い、先にホストのIPv4/IPv6 forwardingを有効化してから `docker compose -f docker-compose.gateway.yml up -d` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
