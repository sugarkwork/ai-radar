---
name: "Vaultwarden"
genre: "other"
url: "https://github.com/dani-garcia/vaultwarden"
repo: "dani-garcia/vaultwarden"
license: "AGPL-3.0"
stars: 73240
language: "Rust"
created: "2018-02-17"
updated: "2026-12-24"
forks: 3687
open_issues: 55
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 12903
archived: false
flags: ["unverified"]
risk_notes: "投稿の「free ones」という表現について、READMEは利用料金やセルフホストの運用コストを明記していません。無料で使えることや総コストは確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2135778711165178062"]
fetched_at: "2026-12-24T17:34:23.197934+00:00"
---

# Vaultwarden

## 出来ること

- Bitwarden Client APIの代替サーバー実装として、公式Bitwardenクライアントとの互換性をうたっています。READMEにはPersonal Vault、Send、添付ファイル、組織機能、二要素認証などが機能として列挙されています。

## 目的・背景

- 公式サービスのリソース負荷が高い場合に向けた、セルフホスト用の代替サーバー実装として説明されています。

## 依存関係

- READMEはRust製と記載しています。推奨導入方法はコンテナイメージの利用です。

## 実行条件

- コンテナでの実行例が掲載されています。Web Vaultを使うにはHTTPSとWeb Crypto APIのセキュアコンテキストが必要で、READMEはリバースプロキシの利用も推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例では、`vaultwarden/server:latest`を取得し、`/data/`にホスト側ボリュームをマウントしてコンテナを起動します。Web Vaultを利用する場合はHTTPSを有効にします。

## 変更履歴

- 2026-12-24: 初回登録
