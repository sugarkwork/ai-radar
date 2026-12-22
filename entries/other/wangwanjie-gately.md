---
name: "Gately"
genre: "other"
url: "https://github.com/wangwanjie/gately"
repo: "wangwanjie/gately"
license: "Apache-2.0"
stars: 959
language: "Go"
created: "2026-10-15"
updated: "2026-12-20"
forks: 123
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 724538
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135099235099898144"]
fetched_at: "2026-12-22T02:16:59.976244+00:00"
---

# Gately

## 出来ること

- 公式READMEは、Web UI付きのセルフホスト型ゲートウェイとして、リバースプロキシ、自動HTTPS、動的DNS、NATトラバーサル、WAF、侵入検知に伴うBANなどを一つのバイナリで提供すると説明しています。各機能の実機での動作や効果はここでは独立検証していません。

## 目的・背景

- 作者は、家庭内ネットワークやサーバーの入口で、インターネットから各サービスへの通信をまとめて扱う用途を説明しています。

## 依存関係

- READMEに記載されたDocker起動例では、Dockerを使います。その他の依存関係は、このREADME抜粋からは確認できません。

## 実行条件

- READMEのDocker例はホストネットワークとNET_ADMIN capabilityを指定します。ホストネットワークは設定したポートでの待受に使い、NET_ADMINがない場合もBANはGately自身のサービスには適用されるが、ホストファイアウォールには反映されないとREADMEは説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `docker run -d --name gately --network host --cap-add NET_ADMIN -v ./gately-data:/etc/gately ghcr.io/wangwanjie/gately:latest`。起動後、`http://<device-ip>:16680`を開き、初期ログイン情報として`admin` / `gately.cn`を使い、要求されたらパスワードを変更する手順です。Dockerモジュールを使う場合は`-v /var/run/docker.sock:/var/run/docker.sock`を追加する、とREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
