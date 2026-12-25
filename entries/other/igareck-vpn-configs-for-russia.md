---
name: "VPN Configs for Russia"
genre: "other"
url: "https://github.com/igareck/vpn-configs-for-russia"
repo: "igareck/vpn-configs-for-russia"
flags: ["unverified"]
risk_notes: "ロシア国内での検査頻度や速度・可用性は作者の説明であり、独立した測定結果は未確認。公共ノードの運営者や通信の機密性は保証されていないため、重要なアカウントや機密情報の利用には注意が必要。"
stars: 10162
forks: 501
open_issues: 263
size_kb: 344521
language: "unknown"
created: "2025-11-13"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2136234212596592881"]
fetched_at: "2026-12-25T04:42:09.379205+00:00"
---

# VPN Configs for Russia

## 出来ること

- VLESS、Trojan、Shadowsocks、Hysteria2、VMess、Tuicなどの公開VPN設定をTXT・YAML・JSONの購読形式で提供する。作者によると、ロシア国内のサーバーで到達性、遅延、速度を検査し、低速・動作しない設定を除外して2～4時間ごとに更新する。

## 目的・背景

- ロシアでのネットワーク制限下で利用するため、公開設定を分類・更新して共有するリポジトリ。CIDR・SNIの許可リストと拒否リストによる分類が説明されている。利用可能性は接続環境によって変わり得る。

## 依存関係

- 購読形式に対応したクライアントが必要。READMEはKaring、Clash Verge Rev、Clash Mi、v2rayN、Happ、Streisand、Throneを例示している。個別のバージョン要件は不明。

## 実行条件

- 利用者は対応クライアントに購読URLを読み込ませる。READMEでは汎用のプロキシ一覧形式と、特定クライアント向けのヘルスチェック・経路設定付き形式を区別している。OSの具体的な要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリで用途に合う購読ファイルを選ぶ。
2. RAWリンクをコピーする。ミラーを使う場合は対象ファイルのRAW、Open Raw、View Raw等を選ぶ。
3. 対応クライアントに購読URLをインポートする。

## 変更履歴

- 2026-12-25: 初回登録
