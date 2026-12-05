---
name: "Internet Pi"
genre: "other"
url: "https://github.com/geerlingguy/internet-pi"
repo: "geerlingguy/internet-pi"
license: "MIT"
stars: 4722
language: "Jinja"
created: "2021-04-04"
updated: "2026-11-22"
forks: 486
open_issues: 11
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 271
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、インターネット監視は毎日かなりのデータをダウンロードするため、従量制接続では速度テスト頻度の調整または監視の無効化が必要。Ubuntu for PiとArch Linuxは動作する可能性があるとされるが、テスト済みではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119676358678716516"]
fetched_at: "2026-11-23T12:52:53.696646+00:00"
---

# Internet Pi

> 出典の確認日時: 2026-11-23 12:52 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- PrometheusとGrafana、Speedtest.netの速度テストやHTTPテスト用コンテナを構成し、稼働時間、ping、速度テスト結果を時系列で監視する。Pi-holeによるネットワーク全体の広告ブロックとローカルDNSも構成できる。任意機能としてShelly Plug、AirGradient DIY、Starlinkの監視に対応する。

## 目的・背景

- 作者は長年、インターネット関連の用途に複数のRaspberry Piを使っており、DNS、広告ブロック、監視の設定を一つのAnsibleプロジェクトにまとめたと説明している。

## 依存関係

- READMEのセットアップ手順ではAnsibleのインストールと、requirements.ymlに記載されたAnsibleコレクションの導入が必要。

## 実行条件

- Raspberry Pi 4 Model B以降を推奨。Raspberry Pi OS（32-bit・64-bit）と一般的なDebianでテスト済み。ほかのコンピューターやVMでも動作する可能性があるが、定期的にテストされているのはRaspberry Piのみ。速度テストは日々かなりのデータを消費する可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ansibleを用意し、リポジトリをcloneする。`ansible-galaxy collection install -r requirements.yml`を実行し、`example.inventory.ini`を`inventory.ini`へ、`example.config.yml`を`config.yml`へコピーして環境に合わせて編集する。最後に`ansible-playbook main.yml`を実行する。

## 変更履歴

- 2026-12-05: 初回登録
