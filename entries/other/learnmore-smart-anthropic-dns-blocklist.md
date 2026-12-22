---
name: "anthropic-dns-blocklist"
genre: "other"
url: "https://github.com/Learnmore-smart/anthropic-dns-blocklist"
repo: "Learnmore-smart/anthropic-dns-blocklist"
license: "unknown"
stars: 4
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 14
archived: false
flags: ["unverified"]
risk_notes: "遮断効果と各環境での実用性・再現性は未確認。READMEはMITNA-1.0（LicenseRef-MITNA-1.0）と説明し、Anthropic, PBCおよびその支配下の事業体を権利付与の対象外としている。ライセンス条件の詳細はREADME記載の範囲で確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:17:08.700534+00:00"
---

# anthropic-dns-blocklist

## 出来ること

- READMEによると、Anthropic関連ドメインをDNS sinkholeおよびフィルターリストでブロックする用途のリポジトリ。`core`はAnthropicとClaude関連、`extended`はそれらに加えてBun、Stainlessなどの関連会社を含む任意選択のリスト。AdGuard Home、uBlock Origin、Pi-hole、NextDNS、dnsmasq、Unbound、BIND/PowerDNS RPZ、Clash/Mihomo/Surge、`/etc/hosts`向けの形式を生成する。遮断効果は独立検証していない。

## 目的・背景

- READMEは、ネットワーク上のDNSを適用点にして、端末ごとにソフトウェアを導入せずAnthropicのインフラへの名前解決を止める目的を説明している。README記載のドメイン数はcore 18、extended 25。

## 依存関係

- READMEには外部依存パッケージの記載がない。生成スクリプトはPythonで実行する手順が示されている。

## 実行条件

- READMEのQuickstartは`python scripts/build.py`で`dist/core/`と`dist/extended/`を生成する。Pythonの必要バージョンや対応OSはREADMEに記載されていない。生成結果を利用するには、使用するDNSリゾルバー等が対応する形式を選び、その出力を登録する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで`python scripts/build.py`を実行する。READMEの例ではAdGuard Home/uBlock向けに`dist/core/adguard.txt`、Pi-hole向けに`dist/core/hosts.txt`を利用する。`extended`を使う場合は、関連会社ドメインも含む点を確認して選択する。

## 変更履歴

- 2026-12-22: 初回登録
