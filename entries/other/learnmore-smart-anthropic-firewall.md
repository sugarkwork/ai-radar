---
name: "anthropic-firewall"
genre: "other"
url: "https://github.com/Learnmore-smart/anthropic-firewall"
repo: "Learnmore-smart/anthropic-firewall"
license: "unknown"
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたIP範囲の網羅性や各ルールの実用性は独立に検証していません。READMEはMITNA-1.0（LicenseRef-MITNA-1.0）と説明し、Anthropicおよび関連事業体を利用許諾の対象外としています。GitHub APIのライセンス値はunknownです。 GitHub APIでライセンスを確認できていません。"
stars: 5
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:14:25.097641+00:00"
---

# anthropic-firewall

## 出来ること

- READMEによると、AnthropicのIP範囲データをファイアウォール設定へ変換し、nftables、ipset、ufw、pf、Cloudflare WAF、AWS WAF、nginx、Caddy、HAProxy向けの出力を生成します。READMEはデータセットをIPv4 83プレフィックス、IPv6 2プレフィックスと説明していますが、範囲の網羅性は独立に確認していません。

## 目的・背景

- READMEでは、公開ブロックリストに欠落があるとして、Claudeのウェブ閲覧用ブラウザーの送信元アドレスや受信サービス範囲を含むデータをまとめ、CIDRを統合して配備用設定を生成すると説明しています。これはリポジトリ作者の説明です。

## 依存関係

- READMEの更新手順はcurlで複数の公開情報源からデータを取得すると記載しています。追加の実行時依存関係はREADMEから確認できません。

## 実行条件

- README記載のQuickstartは `python scripts/generate.py` です。更新確認には `python scripts/update.py --dry-run` を案内しています。配備コマンド例にはsudoとnftables、ipset、またはufwが登場します。OS別の対応条件やPythonの必要バージョンはREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `python scripts/generate.py` を実行するとdist/へ設定ファイルを生成するとREADMEにあります。出力先は `--out` で指定でき、プロファイルは `--profile all`、`egress-only`、`crawlers-only` から選べます。READMEにはnftables、ipset、ufw向けの配備例もあります。

## 変更履歴

- 2026-12-22: 初回登録
