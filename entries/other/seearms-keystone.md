---
name: "Keystone"
genre: "other"
url: "https://github.com/seeARMS/keystone"
repo: "seeARMS/keystone"
license: "Apache-2.0"
stars: 1749
language: "Python"
created: "2026-12-01"
updated: "2026-12-27"
forks: 199
open_issues: 70
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8622
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は第三者HDカメラを最大10台接続できると主張する一方、READMEはAI Portが最大3台のHDカメラに対応すると記載。 投稿文は第三者カメラを最大10台接続できると述べていますが、添付READMEではAI Portの説明が「up to three HD cameras」となっており、台数が一致しません。READMEの対象機能に関する説明を本文に採用しました。記載された機能の実機動作は独立検証していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2131228876307337354"]
fetched_at: "2026-12-27T20:56:08.898182+00:00"
---

# Keystone

## 出来ること

- READMEによると、KeystoneはUniFi Protectに仮想AI Key（任意で仮想AI Port）として登録し、ローカル検索、イベント説明、顔・ナンバープレート認識、第三者カメラのスマート検知、音声文字起こしなどを利用できるソフトウェアです。機能ごとに既定で無効のものや、OllamaまたはAPIのビジョンモデルを必要とするものがあります。

## 目的・背景

- READMEは、UniFi ProtectのAI機能を手持ちのコンピューターとオープンモデルでローカルに提供する無料ソフトウェアとして説明しています。作者はUbiquitiと提携・公式承認されたプロジェクトではないと明記しています。

## 依存関係

- 導入方法によって異なります。READMEのLinux向けDocker Compose手順ではDocker ComposeとPython 3を使用します。イベント説明にはOllamaまたはAPIのビジョンモデルが必要です。検索はCPU上で追加設定なしに動作するとREADMEに記載されています。

## 実行条件

- READMEはHome Assistant OS、Docker Compose、Proxmox VE、Debian/Ubuntu、Unraid、Apple Silicon搭載macOS、Pythonによる手動導入を案内しています。UniFi Protect 7.3.74、7.4.112、7.4.114でテストしたとの記載があります。第三者カメラのAI Port接続台数は、投稿文の最大10台という主張とREADMEの最大3台という記載が食い違います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のLinux向けDocker Compose手順: `mkdir keystone && cd keystone`、`curl -fsSLO https://raw.githubusercontent.com/seeARMS/keystone/main/docker-compose.yml`、`curl -fsSLO https://raw.githubusercontent.com/seeARMS/keystone/main/scripts/setup-compose.py`、`python3 setup-compose.py`、`docker compose up -d`。起動後、UniFi Protectの「UniFi Devices」でKeystoneを登録し、KeystoneとProtectの各機能を有効化します。

## 変更履歴

- 2026-12-27: 初回登録
